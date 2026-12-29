# 6. ViewSets & Routers

公式ページ: [Tutorial 6: ViewSets & Routers](https://www.django-rest-framework.org/tutorial/6-viewsets-and-routers/)

このページで作るものはページ 5 までのビューを ViewSet にまとめ、URL をルーターに任せたものです。最後には、公式チュートリアルの完成形に一致します。

## ステップ 6-1: ビューを ViewSet に書き換える

公式ページのセクション: [Refactoring to use ViewSets](https://www.django-rest-framework.org/tutorial/6-viewsets-and-routers/#refactoring-to-use-viewsets)

### 目的

`UserList` と `UserDetail` を `UserViewSet` に、`SnippetList`、`SnippetDetail`、`SnippetHighlight` を `SnippetViewSet` にまとめます。`api_root` はまだ残します。ルーターを使う次のステップで削除します。

### 作業

`tutorial/snippets/views.py` の内容を、次のものにしてください。

```python
from django.contrib.auth.models import User
from rest_framework import permissions
from rest_framework import renderers
from rest_framework import viewsets
from rest_framework.decorators import action, api_view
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


class SnippetViewSet(viewsets.ModelViewSet):
    """
    This ViewSet automatically provides `list`, `create`, `retrieve`,
    `update` and `destroy` actions.

    Additionally we also provide an extra `highlight` action.
    """

    queryset = Snippet.objects.all()
    serializer_class = SnippetSerializer
    permission_classes = [permissions.IsAuthenticatedOrReadOnly, IsOwnerOrReadOnly]

    @action(detail=True, renderer_classes=[renderers.StaticHTMLRenderer])
    def highlight(self, request, *args, **kwargs):
        snippet = self.get_object()
        return Response(snippet.highlighted)

    def perform_create(self, serializer):
        serializer.save(owner=self.request.user)


class UserViewSet(viewsets.ReadOnlyModelViewSet):
    """
    This viewset automatically provides `list` and `retrieve` actions.
    """

    queryset = User.objects.all()
    serializer_class = UserSerializer
```

`ModelViewSet` は、読み取りと作成・更新・削除のすべてを提供します。`ReadOnlyModelViewSet` は、読み取りだけを提供します。`@action` で、`highlight` のような通常の操作以外のエンドポイントを追加できます。

### 確認

このステップだけでは `python manage.py check` は失敗します。`snippets/urls.py` がまだ `SnippetList` や `UserDetail` のような旧ビューを参照しているためです。次のようなエラーが出たら、`views.py` の書き換え自体は正しいので、戻さずに次のステップへ進んでください。

```text
AttributeError: module 'snippets.views' has no attribute 'SnippetList'. Did you mean '.SnippetViewSet' instead of '.SnippetList'?
```

`urls.py` を ViewSet に付け替えたステップ 6-2 の終わりで `python manage.py check` が成功すれば、このステップも終わりです。

## ステップ 6-2: ViewSet を URL に明示的に結び付ける

公式ページのセクション: [Binding ViewSets to URLs explicitly](https://www.django-rest-framework.org/tutorial/6-viewsets-and-routers/#binding-viewsets-to-urls-explicitly)

### 目的

ViewSet を HTTP メソッドに結び付けて、通常のビューとして使う方法を確認します。次のステップで、ルーターに任せます。

### 作業

`tutorial/snippets/urls.py` の内容を、次のものにしてください。

```python
from django.urls import path
from rest_framework import renderers
from rest_framework.urlpatterns import format_suffix_patterns
from snippets.views import api_root, SnippetViewSet, UserViewSet

snippet_list = SnippetViewSet.as_view({"get": "list", "post": "create"})
snippet_detail = SnippetViewSet.as_view(
    {"get": "retrieve", "put": "update", "patch": "partial_update", "delete": "destroy"}
)
snippet_highlight = SnippetViewSet.as_view(
    {"get": "highlight"}, renderer_classes=[renderers.StaticHTMLRenderer]
)
user_list = UserViewSet.as_view({"get": "list"})
user_detail = UserViewSet.as_view({"get": "retrieve"})

urlpatterns = format_suffix_patterns(
    [
        path("", api_root),
        path("snippets/", snippet_list, name="snippet-list"),
        path("snippets/<int:pk>/", snippet_detail, name="snippet-detail"),
        path(
            "snippets/<int:pk>/highlight/", snippet_highlight, name="snippet-highlight"
        ),
        path("users/", user_list, name="user-list"),
        path("users/<int:pk>/", user_detail, name="user-detail"),
    ]
)
```

### 確認

次のコマンドが成功し、サーバーで一覧と個別の表示とハイライトの表示ができれば、このステップは終わりです。

```bash
python manage.py check
python manage.py runserver
```

## ステップ 6-3: ルーターに URL を任せる

公式ページのセクション: [Using Routers](https://www.django-rest-framework.org/tutorial/6-viewsets-and-routers/#using-routers)

### 目的

ViewSet を登録するだけで、URL を自動で作ります。入口の表示も、ルーターが自動で作ります。

### 作業

`tutorial/snippets/urls.py` の内容を、次のものにしてください。

```python
from django.urls import path, include
from rest_framework.routers import DefaultRouter

from snippets import views

# Create a router and register our ViewSets with it.
router = DefaultRouter()
router.register(r"snippets", views.SnippetViewSet, basename="snippet")
router.register(r"users", views.UserViewSet, basename="user")

# The API URLs are now determined automatically by the router.
urlpatterns = [
    path("", include(router.urls)),
]
```

`tutorial/snippets/views.py` から、`api_root` 関数と、それにだけ必要な `api_view` と `reverse` の import を削除します。完成形は、次のとおりです。

```python
from django.contrib.auth.models import User
from rest_framework import permissions, renderers, viewsets
from rest_framework.decorators import action
from rest_framework.response import Response

from snippets.models import Snippet
from snippets.permissions import IsOwnerOrReadOnly
from snippets.serializers import SnippetSerializer, UserSerializer


class SnippetViewSet(viewsets.ModelViewSet):
    """
    This viewset automatically provides `list`, `create`, `retrieve`,
    `update` and `destroy` actions.

    Additionally we also provide an extra `highlight` action.
    """
    queryset = Snippet.objects.all()
    serializer_class = SnippetSerializer
    permission_classes = (
        permissions.IsAuthenticatedOrReadOnly,
        IsOwnerOrReadOnly, )

    @action(detail=True, renderer_classes=[renderers.StaticHTMLRenderer])
    def highlight(self, request, *args, **kwargs):
        snippet = self.get_object()
        return Response(snippet.highlighted)

    def perform_create(self, serializer):
        serializer.save(owner=self.request.user)


class UserViewSet(viewsets.ReadOnlyModelViewSet):
    """
    This viewset automatically provides `list` and `retrieve` actions.
    """
    queryset = User.objects.all()
    serializer_class = UserSerializer
```

### 確認

次のコマンドが成功すれば、このステップは終わりです。

```bash
python manage.py check
python manage.py runserver
```

ブラウザで `http://127.0.0.1:8000/` を開くと、ルーターが作った入口が表示されます。`/snippets/` と `/users/` と、`/snippets/<id>/highlight/` が使えれば、このステップは終わりです。

## ステップ 6-4: 終了地点 71c53d2 と照合する

公式ページのセクション: [Trade-offs between views vs ViewSets](https://www.django-rest-framework.org/tutorial/6-viewsets-and-routers/#trade-offs-between-views-vs-viewsets)（この節はコードの変更がなく、確認だけのステップです）

### 目的

このリポジトリの完成形が、公式チュートリアル 6 の完成形と一致することを確認し、公式リポジトリの `71c53d2` にだけ残るデプロイ用の追加分を分けて扱います。

### 確認

次の内容が揃っていれば、チュートリアルの終了地点です。

- `snippets/models.py`: `owner` と `highlighted` を持ち、保存のたびにハイライトを作り直す。
- `snippets/serializers.py`: `HyperlinkedModelSerializer` を使い、`highlight` を持つ。
- `snippets/permissions.py`: `IsOwnerOrReadOnly` がある。
- `snippets/views.py`: `SnippetViewSet` と `UserViewSet` だけがある。
- `snippets/urls.py`: `DefaultRouter` を使っている。
- `tutorial/settings.py`: `REST_FRAMEWORK` にページ分けの設定がある。

`71c53d2` には、チュートリアル 1 から 6 では説明しない追加分があります。必要でない場合は、追加しなくてもチュートリアルは終わっています。

| 追加分 | 内容 |
| --- | --- |
| `drf_spectacular` | `/schema/` と `/docs/` を出すための設定と URL |
| `whitenoise` と `dj-database-url` | デプロイ用の静的ファイルとデータベースの設定 |
| `snippets/fixtures/` と `restore.sh` | サンプルデータの読み込み用 |
| `pyproject.toml` と `uv.lock` | 依存関係の固定用 |

この追加分まで合わせる場合は、まずパッケージをインストールしてください。

```bash
source .venv/bin/activate
pip install drf-spectacular whitenoise dj-database-url
```

次に、`tutorial/tutorial/settings.py` の `REST_FRAMEWORK` に `DEFAULT_SCHEMA_CLASS` を追加し、`SPECTACULAR_SETTINGS` を追加します。

```python
REST_FRAMEWORK = {
    "DEFAULT_PAGINATION_CLASS": "rest_framework.pagination.PageNumberPagination",
    "PAGE_SIZE": 10,
    "DEFAULT_SCHEMA_CLASS": "drf_spectacular.openapi.AutoSchema",
}

SPECTACULAR_SETTINGS = {
    "TITLE": "Pastebin API",
    "DESCRIPTION": "A Web API for creating and viewing highlighted code snippets.",
    "VERSION": "1.0.0",
    "SERVE_INCLUDE_SCHEMA": False,
}
```

`tutorial/tutorial/urls.py` には、スキーマとドキュメント用の URL を追加します。

```python
from django.urls import include, path
from drf_spectacular.views import SpectacularAPIView, SpectacularSwaggerView

urlpatterns = [
    path("", include("snippets.urls")),
    path("api-auth/", include("rest_framework.urls", namespace="rest_framework")),
    path("schema/", SpectacularAPIView.as_view(), name="schema"),
    path("docs/", SpectacularSwaggerView.as_view(url_name="schema"))
]
```

`SECRET_KEY` とデータベースの接続方法は、公式リポジトリのものをそのままコピーしないでください。自分の環境に合わせて設定してください。

### 確認

次のコマンドが成功し、ブラウザで `/docs/` が開ければ、追加分までの照合は終わりです。

```bash
python manage.py check
python manage.py runserver
```

チュートリアル 1 から 6 までの手順は、ここで終わりです。
