# 5. Relationships & Hyperlinked APIs

公式ページ: [Tutorial 5: Relationships & Hyperlinked APIs](https://www.django-rest-framework.org/tutorial/5-relationships-and-hyperlinked-apis/)

このページで作るものは関係を主キーではなく URL で表す API です。API の入口となるルートの表示と、ハイライト済み HTML の表示も追加します。

## ステップ 5-1: API の入口を作る

公式ページのセクション: [Creating an endpoint for the root of our API](https://www.django-rest-framework.org/tutorial/5-relationships-and-hyperlinked-apis/#creating-an-endpoint-for-the-root-of-our-api)

### 目的

`/snippets/` と `/users/` の一覧へのリンクを返す、API の入口を作ります。

### 作業

`tutorial/snippets/views.py` に、次の関数を追加します。

```python
from rest_framework.decorators import api_view
from rest_framework.response import Response
from rest_framework.reverse import reverse


@api_view(["GET"])
def api_root(request, format=None):
    return Response(
        {
            "users": reverse("user-list", request=request, format=format),
            "snippets": reverse("snippet-list", request=request, format=format),
        }
    )
```

`reverse` は、URL パターンの名前から完全な URL を作ります。名前は、次のステップで `snippets/urls.py` に付けます。

### 確認

次のコマンドが成功すれば、このステップは終わりです。

```bash
python manage.py check
```

## ステップ 5-2: ハイライト済み HTML を表示するエンドポイントを作る

公式ページのセクション: [Creating an endpoint for the highlighted snippets](https://www.django-rest-framework.org/tutorial/5-relationships-and-hyperlinked-apis/#creating-an-endpoint-for-the-highlighted-snippets)

### 目的

スニペットを JSON ではなく、ハイライト済みの HTML として表示するエンドポイントを作ります。

### 作業

`tutorial/snippets/views.py` に、次のクラスを追加します。

```python
from rest_framework import renderers


class SnippetHighlight(generics.GenericAPIView):
    queryset = Snippet.objects.all()
    renderer_classes = [renderers.StaticHTMLRenderer]

    def get(self, request, *args, **kwargs):
        snippet = self.get_object()
        return Response(snippet.highlighted)
```

`tutorial/snippets/urls.py` に、次の 2 行を追加します。

```python
path("", views.api_root),
path("snippets/<int:pk>/highlight/", views.SnippetHighlight.as_view()),
```

この時点の `snippets/views.py` 全体は、次の形になります。

```python
from django.contrib.auth.models import User
from rest_framework import generics
from rest_framework import permissions
from rest_framework import renderers
from rest_framework.decorators import api_view
from rest_framework.response import Response
from rest_framework.reverse import reverse
from snippets.models import Snippet
from snippets.permissions import IsOwnerOrReadOnly
from snippets.serializers import SnippetSerializer, UserSerializer


@api_view(["GET"])
def api_root(request, format=None):
    return Response(
        {
            "users": reverse("user-list", request=request, format=format),
            "snippets": reverse("snippet-list", request=request, format=format),
        }
    )


class SnippetList(generics.ListCreateAPIView):
    queryset = Snippet.objects.all()
    serializer_class = SnippetSerializer
    permission_classes = [permissions.IsAuthenticatedOrReadOnly]

    def perform_create(self, serializer):
        serializer.save(owner=self.request.user)


class SnippetDetail(generics.RetrieveUpdateDestroyAPIView):
    queryset = Snippet.objects.all()
    serializer_class = SnippetSerializer
    permission_classes = [permissions.IsAuthenticatedOrReadOnly, IsOwnerOrReadOnly]


class SnippetHighlight(generics.GenericAPIView):
    queryset = Snippet.objects.all()
    renderer_classes = [renderers.StaticHTMLRenderer]

    def get(self, request, *args, **kwargs):
        snippet = self.get_object()
        return Response(snippet.highlighted)


class UserList(generics.ListAPIView):
    queryset = User.objects.all()
    serializer_class = UserSerializer


class UserDetail(generics.RetrieveAPIView):
    queryset = User.objects.all()
    serializer_class = UserSerializer
```

### 確認

次のコマンドが成功すれば、このステップは終わりです。

```bash
python manage.py check
```

## ステップ 5-3: シリアライザーをハイパーリンクを使う形に変える

公式ページのセクション: [Hyperlinking our API](https://www.django-rest-framework.org/tutorial/5-relationships-and-hyperlinked-apis/#hyperlinking-our-api)

### 目的

シリアライザーを `HyperlinkedModelSerializer` に変え、関係を URL で表します。あわせて、ハイライト済み HTML へのリンクを `highlight` フィールドとして出します。

### 作業

`tutorial/snippets/serializers.py` の内容を、次のものにしてください。

```python
from django.contrib.auth.models import User
from rest_framework import serializers

from snippets.models import Snippet


class SnippetSerializer(serializers.HyperlinkedModelSerializer):
    owner = serializers.ReadOnlyField(source="owner.username")
    highlight = serializers.HyperlinkedIdentityField(
        view_name="snippet-highlight", format="html"
    )

    class Meta:
        model = Snippet
        fields = [
            "url",
            "id",
            "highlight",
            "owner",
            "title",
            "code",
            "linenos",
            "language",
            "style",
        ]


class UserSerializer(serializers.HyperlinkedModelSerializer):
    snippets = serializers.HyperlinkedRelatedField(
        many=True, view_name="snippet-detail", read_only=True
    )

    class Meta:
        model = User
        fields = ["url", "id", "username", "snippets"]
```

`HyperlinkedModelSerializer` は、主キーではなく URL を使います。`url` フィールドが自動で付きます。`highlight` フィールドの `format="html"` は、形式の指定付きの URL でも `.html` を使うための指定です。

注意: シリアライザーを直接作るときは、`context={"request": request}` を渡してください。完全な URL を作るために、リクエストの情報が必要です。`GenericAPIView` の下位クラスでは、`get_serializer_context()` が自動で渡します。

### 確認

次のコマンドが成功すれば、このステップは終わりです。

```bash
python manage.py check
```

## ステップ 5-4: URL パターンに名前を付ける

公式ページのセクション: [Making sure our URL patterns are named](https://www.django-rest-framework.org/tutorial/5-relationships-and-hyperlinked-apis/#making-sure-our-url-patterns-are-named)

### 目的

ハイパーリンクを作るために、すべての URL パターンに名前を付けます。

### 作業

`tutorial/snippets/urls.py` の内容を、次のものにしてください。

```python
from django.urls import path
from rest_framework.urlpatterns import format_suffix_patterns
from snippets import views

# API endpoints
urlpatterns = format_suffix_patterns(
    [
        path("", views.api_root),
        path("snippets/", views.SnippetList.as_view(), name="snippet-list"),
        path(
            "snippets/<int:pk>/", views.SnippetDetail.as_view(), name="snippet-detail"
        ),
        path(
            "snippets/<int:pk>/highlight/",
            views.SnippetHighlight.as_view(),
            name="snippet-highlight",
        ),
        path("users/", views.UserList.as_view(), name="user-list"),
        path("users/<int:pk>/", views.UserDetail.as_view(), name="user-detail"),
    ]
)
```

名前の対応は、次のとおりです。

- API の入口: `user-list` と `snippet-list`
- スニペット: `snippet-detail`
- ハイライト: `snippet-highlight`
- ユーザー: `user-detail`

なお、この手動の名前付けはこの時点の都合で、保守性のため永続的に手動で書く必要はありません。次のページのステップ 6-3 では、ViewSet を `DefaultRouter` に登録するだけで、ルーターが `{basename}-list` と `{basename}-detail` と `@action` の `{basename}-{action}` を自動で生成します。例: `basename="snippet"` のとき、`snippet-list` と `snippet-detail` と `snippet-highlight` が作られます。したがって、通常の CRUD は ViewSet + ルーターに任せれば、エンドポイントが増えても `name=` を書き続ける必要はありません。手動で残るのは、ViewSet の外にある独自エンドポイントと、シリアライザ側の `view_name=` との対応です。

### 確認

次のコマンドが成功すれば、このステップは終わりです。

```bash
python manage.py check
```

## ステップ 5-5: 一覧をページ分けする

公式ページのセクション: [Adding pagination](https://www.django-rest-framework.org/tutorial/5-relationships-and-hyperlinked-apis/#adding-pagination)

### 目的

一覧が多くなっても、一度にすべて返さないようにします。1 ページあたり 10 件に分けます。

### 作業

`tutorial/tutorial/settings.py` の末尾に、次の設定を追加します。

```python
REST_FRAMEWORK = {
    "DEFAULT_PAGINATION_CLASS": "rest_framework.pagination.PageNumberPagination",
    "PAGE_SIZE": 10,
}
```

### 確認

次のコマンドが成功すれば、このステップは終わりです。

```bash
python manage.py check
```

## ステップ 5-6: ブラウザでリンクをたどる

公式ページのセクション: [Browsing the API](https://www.django-rest-framework.org/tutorial/5-relationships-and-hyperlinked-apis/#browsing-the-api)

### 目的

ブラウザで API を開き、リンクをたどって移動できることを確認します。

### 作業

開発用サーバーを起動し、ブラウザで `http://127.0.0.1:8000/` を開きます。

### 確認

- 入口に `snippets` と `users` のリンクが表示される。
- スニペットの画面に `highlight` のリンクがあり、開くとハイライト済みの HTML が表示される。
- 一覧がページ分けされ、`next` と `previous` を使って移動できる。

このページは終わりです。サーバーは `Ctrl+C` で停止します。

次のページではビューを ViewSet にまとめ、URL をルーターに任せます。
