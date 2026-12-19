# sigil-db

> **English summary** — An embedded database written in Sigil: fixed-size pages, a B+tree, and an ACID storage core with WAL, checkpointing and recovery (Sigil stage P4, ADR 0044/0045).
>
> Storage format v1 with typed relational API. See the Japanese README for module layout and limits.
>
> Most documents in this repository are in Japanese. AI agents: start with [llms.txt](llms.txt) for a machine-readable summary (what this is, how to try it, constraints, what to read next). The Japanese text below is authoritative.


Sigil で書かれた組込みデータベース。固定ページと B+tree、WAL による ACID な保存核（`goodnasubi/sigil` の P4 段階、ADR 0044・ADR 0045）。

## 概要

本リポジトリは Sigil の第 4 段階（P4 組込みデータベース）の実装です。
ADR 0045（決定 1・決定 2・決定 3）に従い、保存形式 v1 と上限値の純粋な核の上に、排他ロック・WAL 追記・commit レコード・チェックポイント・復旧（リカバリ）・CommitUnknown による ACID な保存核を提供します。

### モジュール構成 (`db/`)

- `db/limits.sigil`: ADR 0045 決定 2 に基づくシステム上限値定数（ページ数 2^24、行 4096B、キー 1024B、列数 64、WAL 総容量 64 MiB 等）と境界検査関数
- `db/error.sigil`: データベース核のエラー型（`DbError`: `Limit`, `UnsupportedFormat`, `Corrupt`, `TypeMismatch`, `Busy`, `CommitUnknown`, `Io`, および関係 API の `DuplicateKey`, `UniqueViolation`, `NotFound`, `Exists`, `InvalidSchema`, `TxAborted`）
- `db/format.sigil`: 共通 96 バイトヘッダ（マジックバイト、バージョン、リトルエンディアン整数、SHA-256 検査値）の符号化・復号・検証
- `db/types.sigil`: 値型（`Int`, `Bool`, `Str`, `Bytes`）の符号化・大小順序比較、行およびキーの符号化・復号
- `db/page.sigil`: 8192 バイト固定長スロットページ構造、アイテム挿入・取得、空き容量計算、整合性検証
- `db/wal.sigil`: WAL レコード構造（Begin, Redo 全ページ像, Commit, Abort, Checkpoint）の生成・検証、および完全な commit 判定（`verify_complete_tx_bundle`）
- `db/checkpoint.sigil`: チェックポイントメタデータ（`checkpoint.meta` 96 バイトヘッダ）の作成・検証
- `db/recovery.sigil`: WAL 走査、中間破損の検出、未完末尾の破棄、完全コミット済み Redo の抽出と冪等なページ適用（復旧）
- `db/database.sigil`: データベースハンドル（`Database`, `Tx`）、ディレクトリ排他ロック（`sigil_db.lock`）、直列化トランザクション、no-steal 私有ページ管理、WAL 追記・同期（`tx_commit`）、5 手順チェックポイント（`checkpoint_database`）
- `db/node.sigil`: ページの復号済み表現 `Node`（アイテム列）と、8192 バイトページとの相互変換（スロットの隙間なし敷き詰めを復号時に厳密検査）
- `db/space.sigil`: メタページ（page 0）の関係層 payload、ページの割当て／解放（空きページ連鎖）、ページ数 2^24 の上限
- `db/btree.sigil`: 8192 バイトページ上の B+tree（挿入・置換・削除・分割・併合・範囲走査・不変条件の検査）
- `db/relation.sigil`: 型付き操作 API（SQL 文字列なし）。表・主キー・二次索引（一意／非一意）、カタログ、`rel_create_table` / `rel_create_index` / `rel_insert` / `rel_replace` / `rel_delete` / `rel_get` / `rel_scan` / `rel_scan_index` / `rel_verify` ほか。API が Err を返した tx は中止され、`tx_rollback` のみ許される
- `db/backup.sigil`: 停止時間を許すバックアップ（新 tx の停止→checkpoint→排他ロック下のコピー→manifest→全件検証→完了印の原子的公開）、`verify_backup`、別の空ディレクトリへの全件検証つき復元 `restore_backup`
- `db/compat.sigil`: 版の方針（現在 1、読める最古 1）と、コピーによる明示移行 `migrate_database`（インプレース自動移行はしない）
- `db/fixture.sigil`: 正例（正常なメタページ・スロットページ・WAL レコード）および負例（検査値不一致、未知バージョン、破損、各種上限超過）の fixture 群


### 仕様書

- [docs/FORMAT_V1.md](docs/FORMAT_V1.md): 保存形式 v1 のバイナリレイアウトおよび上限値の仕様（8 章: バックアップ形式）
- [docs/COMPAT.md](docs/COMPAT.md): 版管理、保存 fixture（`tests/fixtures/`）、コピーによる明示移行
- [docs/COMMON_RULES.md](docs/COMMON_RULES.md): P4-3 へ渡す共通規則

## PostgreSQL v3 サーバー

IPv4/IPv6 の数値アドレスで待ち受け、SCRAM-SHA-256 で認証します。既定は
`127.0.0.1:5432` です。TLS を使用しないため、ループバックまたは隔離網で実行してください。

```bash
sigil build --root . pg_server_runner.sigil main -o sigil-db-server
SIGIL_DB_DIR=./local-db SIGIL_DB_USER=local SIGIL_DB_NAME=local \
  SIGIL_DB_PASSWORD="$TEST_PASSWORD" ./sigil-db-server
```

`SIGIL_DB_HOST` と `SIGIL_DB_PORT` で待受アドレスを指定できます。ポートに
`0` を指定すると OS が選んだポートを起動時に出力します。`SIGIL_DB_WAIT_MS` は
別セッションのトランザクション所有権を待つ期限で、既定は 60,000 ミリ秒です。

単一文の Simple Query と、型 OID を指定したテキスト形式の拡張クエリに対応します。
結果の型 OID は保存核の 4 型（bigint、boolean、text、bytea）で通知します。

## テストの実行

### 前提条件

Sigil コンパイラ（main の完全なコミット `e2b1d629cedecf5cd8c9005e8c7e48e310fa328f` を含む固定版）が必要です。

### テスト実行

付属の `test.sh` スクリプトで整形検査・型検査・SIR 評価器実行・ネイティブバイナリビルド＆実行を一括して確認できます。TCP のループバック試験には Python 3 と IPv4/IPv6 のループバックが必要です。

```bash
./test.sh
```

個別に実行する場合:

```bash
# 整形検査
sigil fmt --check db/*.sigil tests/*.sigil test_runner.sigil

# 型検査
sigil check --root . test_runner.sigil

# SIR 評価器での実行
sigil run --root . test_runner.sigil main

# ネイティブバイナリのビルドと実行
sigil build --root . test_runner.sigil main -o run_tests && ./run_tests
```
