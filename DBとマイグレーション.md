DB アクセスには Drizzle ORM v1 を使用します。`packages/blocks/schema.ts` がテーブル定義と TypeScript の型の定義元です。

## マイグレーションの作成

テーブル定義を変更したら、`packages/blocks` で次のコマンドを実行します。drizzle-kit が `packages/blocks/migrations` にマイグレーションを生成します。DB には接続しません。

```powershell
npx drizzle-kit generate --name <変更名>
```

マイグレーションは1件ごとのフォルダ（`migration.sql` と `snapshot.json`）に生成されます。`schema.ts` とマイグレーションのフォルダを Git で管理し、適用済みのマイグレーションは変更しません。

## マイグレーションの適用

未適用のマイグレーションは、共有バックエンドのデプロイ中にカスタムリソースが Drizzle のマイグレーション（Data API 経由）で適用します。適用履歴は `drizzle.__drizzle_migrations` に記録されます。
テーブルの作成と変更は、デプロイ中のマイグレーションで実行します。DB 接続には Blocks が生成する管理者用 Secret を使用します。

## Aurora

Aurora PostgreSQL 17.11 を Data API 経由で使用します。容量は 0～2 ACU、無操作 300 秒で自動停止します。
ストレージを暗号化します。sandbox の削除ポリシーは Amplify 標準の Delete を使用します。
