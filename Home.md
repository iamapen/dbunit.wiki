## phpunit8で動くdbunit(5.x)を開発のしかた
- dbunit開発用 == プロジェクトA
- 依存解決テスト用 == プロジェクトB


### プロジェクトA で開発ブランチ作成
```bash
git checkout -b 5.x
```

### プロジェクトB で依存テストの準備
```bash
composer require --dev phpunit/phpunit:^8.0
```

composer.jsonに書く
```
{
    "repositories": [
        { "type": "vcs", "url": "C:/projects/poppy/dbunit" }
    ],
    "require-dev": {
        "phpunit/phpunit": "^8.0",
        "phpunit/dbunit": "5.x-dev"
    }
}
```

### プロジェクトA でphpunitを8に更新
composer.json編集
```
-        "php": "^7.1",
-        "phpunit/phpunit": "^7.0",
+        "php": "^7.2",
+        "phpunit/phpunit": "^8.0",

-            "dev-master": "4.0-dev"
+            "dev-master": "5.0-dev"
```
```bash
composer update --with-dependencies phpunit/phpunit
```

### プロジェクトB で依存解決テスト
```bash
composer update phpunit/dbunit
```

あとはプロジェクトAで開発、がんがんcommit。  
依存テストをしたいときはプロジェクトBで composer update phpunit/dbunit 。
