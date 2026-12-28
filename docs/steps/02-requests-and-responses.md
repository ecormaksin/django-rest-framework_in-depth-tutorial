# 2. Requests and Responses

公式ページ: [Tutorial 2: Requests and Responses](https://www.django-rest-framework.org/tutorial/2-requests-and-responses/)

このページで作るものはページ 1 のビューを、REST framework の `Request` と `Response` を使う形に書き換えたものです。ビューの役割は変わりません。入力の取り扱いと、応答の作り方が楽になります。

## ステップ 2-1: Request と Response と状態コードを理解する

公式ページのセクション: [Request objects](https://www.django-rest-framework.org/tutorial/2-requests-and-responses/#request-objects), [Response objects](https://www.django-rest-framework.org/tutorial/2-requests-and-responses/#response-objects), [Status codes](https://www.django-rest-framework.org/tutorial/2-requests-and-responses/#status-codes), [Wrapping API views](https://www.django-rest-framework.org/tutorial/2-requests-and-responses/#wrapping-api-views)

### 目的

ページ 2 で使う 3 つの考え方を確認します。コードの変更はありません。

- `request.data` は、フォームデータだけでなく、JSON を含むさまざまな入力を受け取れます。`POST`、`PUT`、`PATCH` でも使えます。
- `return Response(data)` は、クライアントが求めた形式に合わせて、後から表示の形を決めます。
- 状態コードは数値のまま書くのではなく、`status.HTTP_201_CREATED` のような名前で書きます。意味が読みやすくなります。

### 確認

ページ 1 の `snippet_list` と `snippet_detail` が、JSON を受け取るために `JSONParser` を使っていることを思い出してください。次のステップでは、この部分が `request.data` に置き換わります。

## ステップ 2-2: ビューを @api_view で書き換える

公式ページのセクション: [Pulling it all together](https://www.django-rest-framework.org/tutorial/2-requests-and-responses/#pulling-it-all-together)

### 目的

ページ 1 の関数型ビューに `@api_view` をつけ、REST framework の `Request` と `Response` を使います。

### 作業

`tutorial/snippets/views.py` の内容を、次のものにしてください。`csrf_exempt`、`JSONParser`、`HttpResponse`、`JsonResponse` は使わなくなります。

```python
from rest_framework import status
from rest_framework.decorators import api_view
from rest_framework.response import Response
from snippets.models import Snippet
from snippets.serializers import SnippetSerializer


@api_view(["GET", "POST"])
def snippet_list(request):
    """
    List all code snippets, or create a new snippet.
    """
    if request.method == "GET":
        snippets = Snippet.objects.all()
        serializer = SnippetSerializer(snippets, many=True)
        return Response(serializer.data)

    elif request.method == "POST":
        serializer = SnippetSerializer(data=request.data)
        if serializer.is_valid():
            serializer.save()
            return Response(serializer.data, status=status.HTTP_201_CREATED)
        return Response(serializer.errors, status=status.HTTP_400_BAD_REQUEST)


@api_view(["GET", "PUT", "DELETE"])
def snippet_detail(request, pk):
    """
    Retrieve, update or delete a code snippet.
    """
    try:
        snippet = Snippet.objects.get(pk=pk)
    except Snippet.DoesNotExist:
        return Response(status=status.HTTP_404_NOT_FOUND)

    if request.method == "GET":
        serializer = SnippetSerializer(snippet)
        return Response(serializer.data)

    elif request.method == "PUT":
        serializer = SnippetSerializer(snippet, data=request.data)
        if serializer.is_valid():
            serializer.save()
            return Response(serializer.data)
        return Response(serializer.errors, status=status.HTTP_400_BAD_REQUEST)

    elif request.method == "DELETE":
        snippet.delete()
        return Response(status=status.HTTP_204_NO_CONTENT)
```

### 確認

次のコマンドが成功すれば、このステップは終わりです。

```bash
python manage.py check
```

## ステップ 2-3: URL に形式の指定を付けられるようにする

公式ページのセクション: [Adding optional format suffixes to our URLs](https://www.django-rest-framework.org/tutorial/2-requests-and-responses/#adding-optional-format-suffixes-to-our-urls)

### 目的

応答の形式を URL の末尾に書けるようにします。たとえば `/snippets.json` と書けば、JSON が返ります。

### 作業

`tutorial/snippets/views.py` の 2 つの関数に、`format=None` を追加します。

```python
def snippet_list(request, format=None):
def snippet_detail(request, pk, format=None):
```

`tutorial/snippets/urls.py` の内容を、次のものにしてください。

```python
from django.urls import path
from rest_framework.urlpatterns import format_suffix_patterns
from snippets import views

urlpatterns = [
    path("snippets/", views.snippet_list),
    path("snippets/<int:pk>/", views.snippet_detail),
]

urlpatterns = format_suffix_patterns(urlpatterns)
```

### 確認

次のコマンドが成功すれば、このステップは終わりです。

```bash
python manage.py check
```

## ステップ 2-4: 形式の指定とブラウザ表示を確認する

公式ページのセクション: [How's it looking?](https://www.django-rest-framework.org/tutorial/2-requests-and-responses/#hows-it-looking), [Browsability](https://www.django-rest-framework.org/tutorial/2-requests-and-responses/#browsability)

### 目的

形式の指定と、ブラウザで開いたときに表示される HTML 版を確認します。

### 作業

開発用サーバーを起動します。

```bash
python manage.py runserver
```

別ターミナルで、仮想環境を有効化してから、確認します。

```bash
source .venv/bin/activate
http http://127.0.0.1:8000/snippets/
```

`Accept` ヘッダーで形式を指定します。

```bash
http http://127.0.0.1:8000/snippets/ Accept:application/json
http http://127.0.0.1:8000/snippets/ Accept:text/html
```

URL の末尾で形式を指定します。

```bash
http http://127.0.0.1:8000/snippets.json
http http://127.0.0.1:8000/snippets.api
```

送るデータの形式を変えて、新しいスニペットを作ります。

```bash
http --form POST http://127.0.0.1:8000/snippets/ code="print(123)"
http --json POST http://127.0.0.1:8000/snippets/ code="print(456)"
```

ブラウザで `http://127.0.0.1:8000/snippets/` を開きます。クライアントが求めた形式に応じて、HTML の表示が返ります。

### 確認

- 一覧が表示される。
- `Accept:application/json` と `Accept:text/html` で、返ってくる表示の形が変わる。
- `/snippets.json` と `/snippets.api` が応答する。
- フォーム形式と JSON 形式の両方で作成できる。

このページは終わりです。サーバーは `Ctrl+C` で停止します。

次のページでは関数型ビューをクラス型ビューに書き換えます。
