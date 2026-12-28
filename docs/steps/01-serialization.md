# 1. Serialization

公式ページ: [Tutorial 1: Serialization](https://www.django-rest-framework.org/tutorial/1-serialization/)

このページで作るものはコードの断片を保存して JSON で受け渡す、最初の Web API です。最後には、通常の Django ビューで一覧の表示と作成、個別の表示・更新・削除ができるようになります。

開始地点がコミット `c88ec4d` で、`ModelSerializer` への変更が未コミットの場合、ステップ 1-7 から始めてください。ステップ 1-1 から 1-6 はすでに終わっています。

## ステップ 1-1: 仮想環境と必要なパッケージを確認する

公式ページのセクション: [Setting up a new environment](https://www.django-rest-framework.org/tutorial/1-serialization/#setting-up-a-new-environment)

### 目的

作業に使う Python とパッケージが、仮想環境 `.venv` に入っていることを確認します。

### 作業

`tutorial/` ディレクトリで、次のコマンドを実行します。

```bash
source .venv/bin/activate
python --version
python -m pip list
```

### 確認

`Django`、`djangorestframework`、`Pygments` が表示されれば、このステップは終わりです。公式ページの `python3 -m venv .venv` と `pip install` は、すでにこのリポジトリで済んでいます。もう一度実行する必要はありません。

## ステップ 1-2: プロジェクトとアプリを確認する

公式ページのセクション: [Getting started](https://www.django-rest-framework.org/tutorial/1-serialization/#getting-started)

### 目的

プロジェクト `tutorial` とアプリ `snippets` が作られ、`INSTALLED_APPS` に登録されていることを確認します。

### 確認

`tutorial/tutorial/settings.py` の `INSTALLED_APPS` に、次の 2 行があることを確認します。

```python
INSTALLED_APPS = [
    ...
    "rest_framework",
    "snippets",
]
```

公式ページの `django-admin startproject tutorial` と `python manage.py startapp snippets` は、すでにこのリポジトリで済んでいます。もう一度実行する必要はありません。

## ステップ 1-3: Snippet モデルを確認する

公式ページのセクション: [Creating a model to work with](https://www.django-rest-framework.org/tutorial/1-serialization/#creating-a-model-to-work-with)

### 目的

コードの断片を保存するためのモデル `Snippet` があることを確認します。モデルは、データベースに保存する情報の形を決めます。

### 確認

`tutorial/snippets/models.py` の内容が、次のものと一致していることを確認します。

```python
from django.db import models
from pygments.lexers import get_all_lexers
from pygments.styles import get_all_styles

LEXERS = [item for item in get_all_lexers() if item[1]]
LANGUAGE_CHOICES = sorted([(item[1][0], item[0]) for item in LEXERS])
STYLE_CHOICES = sorted([(item, item) for item in get_all_styles()])

class Snippet(models.Model):
    created = models.DateTimeField(auto_now_add=True)
    title = models.CharField(max_length=100, blank=True, default="")
    code = models.TextField()
    linenos = models.BooleanField(default=False)
    language = models.CharField(
        choices=LANGUAGE_CHOICES, default="python", max_length=100
    )
    style = models.CharField(choices=STYLE_CHOICES, default="friendly", max_length=100)

    class Meta:
        ordering = ["created"]
```

`tutorial/snippets/migrations/0001_initial.py` が存在し、次のコマンドが成功すれば、このステップは終わりです。

```bash
python manage.py check
python manage.py migrate
```

アプリ名を付けない `migrate` は、`snippets` だけでなく `admin`、`auth`、`contenttypes`、`sessions` の未適用分もまとめて適用します。`migrate snippets` のみだとこれらのテーブルが作られず、`runserver` 起動時に未適用マイグレーションの警告が出ます。

`0001_initial.py` が存在しない場合だけ、次のコマンドを実行します。

```bash
python manage.py makemigrations snippets
python manage.py migrate
```

## ステップ 1-4: Serializer クラスを作る

公式ページのセクション: [Creating a Serializer class](https://www.django-rest-framework.org/tutorial/1-serialization/#creating-a-serializer-class)

### 目的

モデルを JSON などの形に変換し、受け取ったデータの検証をする `SnippetSerializer` を作ります。シリアライザーは、モデルと Python の通常のデータ型との橋渡しをします。

### 作業

`tutorial/snippets/serializers.py` の内容を、次のものにしてください。

```python
from rest_framework import serializers
from snippets.models import Snippet, LANGUAGE_CHOICES, STYLE_CHOICES

class SnippetSerializer(serializers.Serializer):
    id = serializers.IntegerField(read_only=True)
    title = serializers.CharField(required=False, allow_blank=True, max_length=100)
    code = serializers.CharField(style={"base_template": "textarea.html"})
    linenos = serializers.BooleanField(required=False)
    language = serializers.ChoiceField(choices=LANGUAGE_CHOICES, default="python")
    style = serializers.ChoiceField(choices=STYLE_CHOICES, default="friendly")

    def create(self, validated_data):
        """
        Create and return a new `Snippet` instance, given the validated data.
        """
        return Snippet.objects.create(**validated_data)

    def update(self, instance, validated_data):
        """
        Update and return an existing `Snippet` instance, given the validated data.
        """
        instance.title = validated_data.get("title", instance.title)
        instance.code = validated_data.get("code", instance.code)
        instance.linenos = validated_data.get("linenos", instance.linenos)
        instance.language = validated_data.get("language", instance.language)
        instance.style = validated_data.get("style", instance.style)
        instance.save()
        return instance
```

### 確認

次のコマンドが成功すれば、このステップは終わりです。

```bash
python manage.py check
```

## ステップ 1-5: シェルでシリアライザーを試す

公式ページのセクション: [Working with Serializers](https://www.django-rest-framework.org/tutorial/1-serialization/#working-with-serializers)

### 目的

ビューを書く前に、シリアライザーがモデルをデータに変換し、データをもとにモデルを作ることを確認します。

### 作業

シェルを開きます。

```bash
python manage.py shell
```

次のコードを順に実行します。

```python
>>> from snippets.models import Snippet
>>> from snippets.serializers import SnippetSerializer
>>> from rest_framework.renderers import JSONRenderer
>>> from rest_framework.parsers import JSONParser

>>> snippet = Snippet(code='foo = "bar"\n')
>>> snippet.save()

>>> snippet = Snippet(code='print("hello, world")\n')
>>> snippet.save()
```

モデルをデータに変換します。

```python
>>> serializer = SnippetSerializer(snippet)
>>> serializer.data
```

データの内容は、保存済みの件数によって `id` が変わります。`code` と `language` と `style` が表示されれば成功です。次に、JSON に変換します。

```python
>>> content = JSONRenderer().render(serializer.data)
>>> content
```

JSON を取り戻し、検証して保存します。

```python
>>> import io

>>> stream = io.BytesIO(content)
>>> data = JSONParser().parse(stream)
>>> serializer = SnippetSerializer(data=data)
>>> serializer.is_valid()
True
>>> serializer.save()
```

最後に、複数のモデルをまとめて変換します。

```python
>>> serializer = SnippetSerializer(Snippet.objects.all(), many=True)
>>> serializer.data
```

リストの形で表示されれば成功です。シェルを終了します。

```python
>>> quit()
```

## ステップ 1-6: ModelSerializer に書き換える

公式ページのセクション: [Using ModelSerializers](https://www.django-rest-framework.org/tutorial/1-serialization/#using-modelserializers)

### 目的

`Serializer` で手書きしていた内容を、モデルから自動で決まる `ModelSerializer` に置き換えます。`create()` と `update()` も自動で用意されます。

### 作業

`tutorial/snippets/serializers.py` の内容を、次のものにしてください。

```python
from rest_framework import serializers
from snippets.models import Snippet


class SnippetSerializer(serializers.ModelSerializer):
    class Meta:
        model = Snippet
        fields = ["id", "title", "code", "linenos", "language", "style"]
```

### 確認

シェルで、自動で決まったフィールドを確認します。

```bash
python manage.py shell
```

```python
>>> from snippets.serializers import SnippetSerializer
>>> serializer = SnippetSerializer()
>>> print(repr(serializer))
```

`id`、`title`、`code`、`linenos`、`language`、`style` が表示されれば成功です。シェルを終了します。

```python
>>> quit()
```

この変更が、開始地点の未コミットの変更と一致します。`git status` で `tutorial/snippets/serializers.py` が変更として表示されれば、ステップ 1-6 は終わっています。

## ステップ 1-7: 通常の Django ビューで API を作る

公式ページのセクション: [Writing regular Django views using our Serializer](https://www.django-rest-framework.org/tutorial/1-serialization/#writing-regular-django-views-using-our-serializer)

### 目的

REST framework の機能を使わず、通常の Django ビューで、スニペットの作成と一覧・個別の操作をできるようにします。

### 作業

`tutorial/snippets/views.py` の内容を、次のものにしてください。

```python
from django.http import HttpResponse, JsonResponse
from django.views.decorators.csrf import csrf_exempt
from rest_framework.parsers import JSONParser
from snippets.models import Snippet
from snippets.serializers import SnippetSerializer


@csrf_exempt
def snippet_list(request):
    """
    List all code snippets, or create a new snippet.
    """
    if request.method == "GET":
        snippets = Snippet.objects.all()
        serializer = SnippetSerializer(snippets, many=True)
        return JsonResponse(serializer.data, safe=False)

    elif request.method == "POST":
        data = JSONParser().parse(request)
        serializer = SnippetSerializer(data=data)
        if serializer.is_valid():
            serializer.save()
            return JsonResponse(serializer.data, status=201)
        return JsonResponse(serializer.errors, status=400)


@csrf_exempt
def snippet_detail(request, pk):
    """
    Retrieve, update or delete a code snippet.
    """
    try:
        snippet = Snippet.objects.get(pk=pk)
    except Snippet.DoesNotExist:
        return HttpResponse(status=404)

    if request.method == "GET":
        serializer = SnippetSerializer(snippet)
        return JsonResponse(serializer.data)

    elif request.method == "PUT":
        data = JSONParser().parse(request)
        serializer = SnippetSerializer(snippet, data=data)
        if serializer.is_valid():
            serializer.save()
            return JsonResponse(serializer.data)
        return JsonResponse(serializer.errors, status=400)

    elif request.method == "DELETE":
        snippet.delete()
        return HttpResponse(status=204)
```

`snippet_list` は、すべてのスニペットの一覧と、新しいスニペットの作成を担当します。`snippet_detail` は、1 つのスニペットの表示・更新・削除を担当します。

`@csrf_exempt` は、CSRF トークンを持たないクライアントからの POST を受け付けるための指定です。正式な API では、REST framework のビューを使う次のページから、もっと適切な扱いになります。

次に、新しいファイル `tutorial/snippets/urls.py` を作り、次の内容を書きます。

```python
from django.urls import path
from snippets import views

urlpatterns = [
    path("snippets/", views.snippet_list),
    path("snippets/<int:pk>/", views.snippet_detail),
]
```

`snippets/urls.py` は、パスとビューを結び付けるファイルです。`tutorial/urls.py` の内容ではありません。`include("snippets.urls")` をこのファイルに書くと、自分自身を取り込む自己参照になってしまいます。すでに `snippets/urls.py` がある場合も、中身が上記と一致しているか確認してください。

最後に、`tutorial/tutorial/urls.py` の `urlpatterns` を、次のものにしてください。

```python
from django.urls import path, include

urlpatterns = [
    path("", include("snippets.urls")),
]
```

`tutorial/urls.py` は、プロジェクト全体の入口です。ルート `path("", ...)` から `snippets.urls` を取り込むだけの、薄い転送の役割しかありません。2 つのファイルは対になって初めて `/snippets/` が有効になります。片方だけを直しても、もう片方が元のままでは一覧も個別の表示も `404` になります。`tutorial/urls.py` だけを直して `snippets/urls.py` に `include("snippets.urls")` が残っていると、`RecursionError` になります。

### 確認

`python manage.py check` だけでは、URL の取り付け忘れや 2 つのファイルの取り違えを検出できません。次のコマンドで、パスがビューに解決されることを確認してください。

```bash
python manage.py check
python manage.py shell -c "from django.urls import resolve; print('LIST:', resolve('/snippets/')); print('DETAIL:', resolve('/snippets/1/'))"
```

`snippets.views.snippet_list` と `snippets.views.snippet_detail` が表示されれば、このステップは終わりです。`Resolver404` が出たら、少なくとも一方のファイルが手順書どおりになっていません。`RecursionError` が出たら、`snippets/urls.py` に `include("snippets.urls")` が入っています。

この段階では、`/admin/` への URL が消えます。公式ページの手順どおりで、後のステップで戻すことはありません。

## ステップ 1-8: 最初の API を動かして確認する

公式ページのセクション: [Testing our first attempt at a Web API](https://www.django-rest-framework.org/tutorial/1-serialization/#testing-our-first-attempt-at-a-web-api)

### 目的

開発用サーバーを起動し、コマンドラインからスニペットの一覧と個別の表示を確認します。

### 作業

ターミナルで開発用サーバーを起動します。

```bash
python manage.py runserver
```

別ターミナルで、仮想環境を有効化して `httpie` をインストールします。

```bash
source .venv/bin/activate
pip install httpie
```

一覧を取得します。

```bash
http GET http://127.0.0.1:8000/snippets/ --unsorted
```

### 確認

`200 OK` と、スニペットのリストが表示されれば成功です。個別の表示も確認します。`2` の部分は、実際に保存されているスニペットの `id` にしてください。

```bash
http GET http://127.0.0.1:8000/snippets/2/ --unsorted
```

`200 OK` と、1 件分のデータが表示されれば、このページは終わりです。サーバーは `Ctrl+C` で停止します。

`404` と HTML が返ってきたら、認証の問題ではありません。この段階のビューには認証や権限のチェックがありません（認証はステップ 4-5 で入ります）。認証の失敗は `401` や `403` になり、未認証でも `GET` は `200` になります。`404` の HTML は、URL が登録されていない、つまりステップ 1-7 の 2 つのファイルのどちらかが手順書どおりになっていないことを示します。まずステップ 1-7 の確認コマンドで解決されるか確かめ、2 つのファイルの中身を上記と照合してください。個別の表示だけが `404` で一覧が `200` の場合は、指定した `id` のスニペットが保存されていない可能性があります。

## ステップ 1-9: ここまでの状態を確認する

公式ページのセクション: [Where are we now](https://www.django-rest-framework.org/tutorial/1-serialization/#where-are-we-now)

### 確認

次の状態になっていれば、ページ 1 は終わりです。

- `snippets/serializers.py` に `ModelSerializer` を使う `SnippetSerializer` がある。
- `snippets/views.py` に `snippet_list` と `snippet_detail` がある。
- `snippets/urls.py` があり、`tutorial/urls.py` から取り込まれている。
- サーバーから `/snippets/` と `/snippets/<id>/` にアクセスできる。

次のページではこの関数型のビューを、REST framework の `Request` と `Response` を使う形に書き換えます。
