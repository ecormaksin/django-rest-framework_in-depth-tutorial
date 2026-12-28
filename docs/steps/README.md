# チュートリアル 1 から 6 までの手順書

公式チュートリアルをページ順に進めるための手順書です。リポジトリの `main` ブランチには完成形しか残っていないため、途中の段階を確認しながら進めることを目的としています。

## 進む順序

| 順番 | ファイル | 公式チュートリアル |
| --- | --- | --- |
| 1 | [01-serialization.md](01-serialization.md) | [Tutorial 1: Serialization](https://www.django-rest-framework.org/tutorial/1-serialization/) |
| 2 | [02-requests-and-responses.md](02-requests-and-responses.md) | [Tutorial 2: Requests and Responses](https://www.django-rest-framework.org/tutorial/2-requests-and-responses/) |
| 3 | [03-class-based-views.md](03-class-based-views.md) | [Tutorial 3: Class-based Views](https://www.django-rest-framework.org/tutorial/3-class-based-views/) |
| 4 | [04-authentication-and-permissions.md](04-authentication-and-permissions.md) | [Tutorial 4: Authentication & Permissions](https://www.django-rest-framework.org/tutorial/4-authentication-and-permissions/) |
| 5 | [05-relationships-and-hyperlinked-apis.md](05-relationships-and-hyperlinked-apis.md) | [Tutorial 5: Relationships & Hyperlinked APIs](https://www.django-rest-framework.org/tutorial/5-relationships-and-hyperlinked-apis/) |
| 6 | [06-viewsets-and-routers.md](06-viewsets-and-routers.md) | [Tutorial 6: ViewSets & Routers](https://www.django-rest-framework.org/tutorial/6-viewsets-and-routers/) |

各ファイルは、公式ページのセクション順にステップを分けています。各ステップの見出しの下には、対応する公式ページのセクションへのリンクを置いています。ステップは 1 つずつ実行し、確認できたら次のステップに進んでください。

## 開始地点

開始地点は、このリポジトリの次の状態です。

- コミット `c88ec4d`（`Working with Serializers`）までがコミット済みです。
- `tutorial/snippets/serializers.py` に未コミットの変更があり、`ModelSerializer` への書き換えが入っています。

この状態であれば、[01-serialization.md](01-serialization.md) のステップ 1-6 は終わっています。ステップ 1-7 から始めてください。`git status` で未コミットの変更が確認できなければ、ステップ 1-1 から順に進めてください。

## 終了地点

終了地点は、[encode/rest-framework-tutorial](https://github.com/encode/rest-framework-tutorial) のコミット `71c53d2` が示す完成形です。

チュートリアル 6 のルーターを使う段階まで進めると、公式チュートリアルのコードとして完成形に一致します。ただし `71c53d2` には、チュートリアル 1 から 6 では説明しない、デプロイ用の設定が含まれています。最終ステップでは、この差分を確認し、必要に応じてだけ合わせます。詳細は [06-viewsets-and-routers.md](06-viewsets-and-routers.md) のステップ 6-4 を参照してください。

## 作業の進め方

- コマンドはすべて、`tutorial/` ディレクトリで実行します。
- 仮想環境 `.venv` を有効化してから、コマンドを実行してください。
- 公式チュートリアルは `cd ~` してから `django-admin startproject tutorial` と書いています。このリポジトリではすでにプロジェクトが作られています。`startproject` や `startapp` は実行しません。
- 公式のコードをそのまま上書きするステップでは、ファイル全体の内容を示しています。既存の内容は残さず、示した内容にしてください。
- 途中で分からなくなったら、前のステップの確認項目に戻ってください。コードを推測で直す前に、確認項目が通る状態に戻してください。

## まず確認すること

```bash
source .venv/bin/activate
python --version
python -m pip list
```

`Django`、`djangorestframework`、`Pygments` が表示されれば、開始条件は満たしています。
