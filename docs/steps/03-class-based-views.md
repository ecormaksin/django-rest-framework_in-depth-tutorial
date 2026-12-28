# 3. Class-based Views

公式ページ: [Tutorial 3: Class-based Views](https://www.django-rest-framework.org/tutorial/3-class-based-views/)

このページで作るものは関数型ビューをクラス型ビューに書き換えたものです。最後には、共通の処理を組み合わせた汎用ビューだけが残り、コードの量が大きく減ります。

## ステップ 3-1: APIView でクラス型ビューに書き換える

公式ページのセクション: [Rewriting our API using class-based views](https://www.django-rest-framework.org/tutorial/3-class-based-views/#rewriting-our-api-using-class-based-views)

### 目的

`snippet_list` と `snippet_detail` を、`APIView` を継承した `SnippetList` と `SnippetDetail` に置き換えます。HTTP メソッドごとに `get`、`post`、`put`、`delete` を分けます。

### 作業

`tutorial/snippets/views.py` の内容を、次のものにしてください。

```python
from snippets.models import Snippet
from snippets.serializers import SnippetSerializer
from django.http import Http404
from rest_framework.views import APIView
from rest_framework.response import Response
from rest_framework import status


class SnippetList(APIView):
    """
    List all snippets, or create a new snippet.
    """

    def get(self, request, format=None):
        snippets = Snippet.objects.all()
        serializer = SnippetSerializer(snippets, many=True)
        return Response(serializer.data)

    def post(self, request, format=None):
        serializer = SnippetSerializer(data=request.data)
        if serializer.is_valid():
            serializer.save()
            return Response(serializer.data, status=status.HTTP_201_CREATED)
        return Response(serializer.errors, status=status.HTTP_400_BAD_REQUEST)


class SnippetDetail(APIView):
    """
    Retrieve, update or delete a snippet instance.
    """

    def get_object(self, pk):
        try:
            return Snippet.objects.get(pk=pk)
        except Snippet.DoesNotExist:
            raise Http404

    def get(self, request, pk, format=None):
        snippet = self.get_object(pk)
        serializer = SnippetSerializer(snippet)
        return Response(serializer.data)

    def put(self, request, pk, format=None):
        snippet = self.get_object(pk)
        serializer = SnippetSerializer(snippet, data=request.data)
        if serializer.is_valid():
            serializer.save()
            return Response(serializer.data)
        return Response(serializer.errors, status=status.HTTP_400_BAD_REQUEST)

    def delete(self, request, pk, format=None):
        snippet = self.get_object(pk)
        snippet.delete()
        return Response(status=status.HTTP_204_NO_CONTENT)
```

`tutorial/snippets/urls.py` の内容を、次のものにしてください。

```python
from django.urls import path
from rest_framework.urlpatterns import format_suffix_patterns
from snippets import views

urlpatterns = [
    path("snippets/", views.SnippetList.as_view()),
    path("snippets/<int:pk>/", views.SnippetDetail.as_view()),
]

urlpatterns = format_suffix_patterns(urlpatterns)
```

### 確認

次のコマンドが成功すれば、このステップは終わりです。

```bash
python manage.py check
python manage.py runserver
```

サーバーを起動した状態で、ページ 2 と同じ方法で一覧と個別の表示を確認してください。表示が変わらなければ成功です。サーバーは `Ctrl+C` で停止します。

## ステップ 3-2: ミックスインを使って共通の処理を組み合わせる

公式ページのセクション: [Using mixins](https://www.django-rest-framework.org/tutorial/3-class-based-views/#using-mixins)

### 目的

一覧の取得や作成のような共通の処理を、ミックスインから取り寄せて組み合わせます。`GenericAPIView` が基本の処理を担い、ミックスインが `list`、`create`、`retrieve`、`update`、`destroy` のような操作を提供します。

### 作業

`tutorial/snippets/views.py` の内容を、次のものにしてください。

```python
from snippets.models import Snippet
from snippets.serializers import SnippetSerializer
from rest_framework import mixins
from rest_framework import generics


class SnippetList(
    mixins.ListModelMixin, mixins.CreateModelMixin, generics.GenericAPIView
):
    queryset = Snippet.objects.all()
    serializer_class = SnippetSerializer

    def get(self, request, *args, **kwargs):
        return self.list(request, *args, **kwargs)

    def post(self, request, *args, **kwargs):
        return self.create(request, *args, **kwargs)


class SnippetDetail(
    mixins.RetrieveModelMixin,
    mixins.UpdateModelMixin,
    mixins.DestroyModelMixin,
    generics.GenericAPIView,
):
    queryset = Snippet.objects.all()
    serializer_class = SnippetSerializer

    def get(self, request, *args, **kwargs):
        return self.retrieve(request, *args, **kwargs)

    def put(self, request, *args, **kwargs):
        return self.update(request, *args, **kwargs)

    def delete(self, request, *args, **kwargs):
        return self.destroy(request, *args, **kwargs)
```

### 確認

次のコマンドが成功すれば、このステップは終わりです。

```bash
python manage.py check
```

## ステップ 3-3: 汎用ビューでコードを減らす

公式ページのセクション: [Using generic class-based views](https://www.django-rest-framework.org/tutorial/3-class-based-views/#using-generic-class-based-views)

### 目的

ミックスインをあらかじめ組み合わせた汎用ビューを使い、ビューを短くします。`SnippetList` と `SnippetDetail` は、対象のクエリとシリアライザーの指定だけになります。

### 作業

`tutorial/snippets/views.py` の内容を、次のものにしてください。

```python
from snippets.models import Snippet
from snippets.serializers import SnippetSerializer
from rest_framework import generics


class SnippetList(generics.ListCreateAPIView):
    queryset = Snippet.objects.all()
    serializer_class = SnippetSerializer


class SnippetDetail(generics.RetrieveUpdateDestroyAPIView):
    queryset = Snippet.objects.all()
    serializer_class = SnippetSerializer
```

### 確認

次のコマンドが成功し、サーバーで一覧と個別の表示ができれば、このページは終わりです。

```bash
python manage.py check
python manage.py runserver
```

次のページではスニペットを作成したユーザーと紐づけ、作成したユーザーだけが変更できるようにします。
