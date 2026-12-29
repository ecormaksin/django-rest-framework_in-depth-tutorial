# 4. Authentication & Permissions

公式ページ: [Tutorial 4: Authentication & Permissions](https://www.django-rest-framework.org/tutorial/4-authentication-and-permissions/)

このページで作るものはスニペットを作成したユーザーと紐づけ、作成したユーザーだけが更新と削除できるようにした API です。未ログインの利用者は、読み取りだけをできます。

## ステップ 4-1: モデルに所有者とハイライト用の情報を追加する

公式ページのセクション: [Adding information to our model](https://www.django-rest-framework.org/tutorial/4-authentication-and-permissions/#adding-information-to-our-model)

### 目的

`Snippet` モデルに、作成したユーザーと、ハイライト済みの HTML を保存するフィールドを追加します。保存のたびにハイライト済み HTML を作り直す処理も追加します。

### 作業

`tutorial/snippets/models.py` の内容を、次のものにしてください。

```python
from django.db import models
from pygments.lexers import get_all_lexers
from pygments.styles import get_all_styles
from pygments.lexers import get_lexer_by_name
from pygments.formatters.html import HtmlFormatter
from pygments import highlight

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
    owner = models.ForeignKey(
        "auth.User", related_name="snippets", on_delete=models.CASCADE
    )
    highlighted = models.TextField()

    class Meta:
        ordering = ["created"]

    def save(self, *args, **kwargs):
        """
        Use the `pygments` library to create a highlighted HTML
        representation of the code snippet.
        """
        lexer = get_lexer_by_name(self.language)
        linenos = "table" if self.linenos else False
        options = {"title": self.title} if self.title else {}
        formatter = HtmlFormatter(style=self.style, linenos=linenos, full=True, **options)
        self.highlighted = highlight(self.code, lexer, formatter)
        super().save(*args, **kwargs)
```

次に、データベースを一度削除して作り直します。公式ページの手順どおりです。すでに保存したスニペットは消えます。
`tutorial/` ディレクトリで実行してください。`rm -r snippets/migrations` のあとに `makemigrations` を実行すると、移行ファイルが作り直されます。

```bash
rm -f db.sqlite3
rm -r snippets/migrations
python manage.py makemigrations snippets
python manage.py migrate
```

### 確認

次のコマンドが成功すれば、このステップは終わりです。

```bash
python manage.py check
```

テスト用にユーザーを作ります。公式ページは `createsuperuser` を使います。ユーザー名とパスワードは自分で決めてください。確認のため、ここでは `amy` を例に挙げます。

```bash
python manage.py createsuperuser
```

## ステップ 4-2: ユーザー用のエンドポイントを追加する

公式ページのセクション: [Adding endpoints for our User models](https://www.django-rest-framework.org/tutorial/4-authentication-and-permissions/#adding-endpoints-for-our-user-models)

### 目的

ユーザーの一覧と個別の表示を、読み取り専用のビューで提供します。ユーザーが持つスニペットは、主キーで表します。

### 作業

`tutorial/snippets/serializers.py` に、`UserSerializer` を追加します。

```python
from django.contrib.auth.models import User

class UserSerializer(serializers.ModelSerializer):
    snippets = serializers.PrimaryKeyRelatedField(
        many=True, queryset=Snippet.objects.all()
    )

    class Meta:
        model = User
        fields = ["id", "username", "snippets"]
```

`tutorial/snippets/views.py` に、`UserList` と `UserDetail` を追加します。

```python
from django.contrib.auth.models import User

class UserList(generics.ListAPIView):
    queryset = User.objects.all()
    serializer_class = UserSerializer

class UserDetail(generics.RetrieveAPIView):
    queryset = User.objects.all()
    serializer_class = UserSerializer
```

`views.py` の先頭に、次の import を追加します。

```python
from snippets.serializers import UserSerializer
```

`tutorial/snippets/urls.py` の `urlpatterns` リストに、次の 2 行を追加します。

```python
path("users/", views.UserList.as_view()),
path("users/<int:pk>/", views.UserDetail.as_view()),
```

### 確認

次のコマンドが成功すれば、このステップは終わりです。

```bash
python manage.py check
```

## ステップ 4-3: スニペットを作成したユーザーと紐づける

公式ページのセクション: [Associating Snippets with Users](https://www.django-rest-framework.org/tutorial/4-authentication-and-permissions/#associating-snippets-with-users)

### 目的

作成のときに、リクエストしたユーザーをスニペットの所有者として保存します。所有者は、送られてくるデータには含まれません。リクエストの情報から取ります。

### 作業

`tutorial/snippets/views.py` の `SnippetList` クラスに、次のメソッドを追加します。

```python
def perform_create(self, serializer):
    serializer.save(owner=self.request.user)
```

### 確認

次のコマンドが成功すれば、このステップは終わりです。

```bash
python manage.py check
```

## ステップ 4-4: シリアライザーに所有者を出す

公式ページのセクション: [Updating our serializer](https://www.django-rest-framework.org/tutorial/4-authentication-and-permissions/#updating-our-serializer)

### 目的

スニペットの表示に、所有者のユーザー名を `owner` として出します。所有者は読み取り専用です。

### 作業

`tutorial/snippets/serializers.py` の `SnippetSerializer` に、次のフィールドを追加します。

```python
owner = serializers.ReadOnlyField(source="owner.username")
```

同じクラスの `Meta` の `fields` に、`"owner",` を追加します。

```python
class Meta:
    model = Snippet
    fields = ["id", "title", "code", "linenos", "language", "style", "owner"]
```

この時点の `snippets/serializers.py` 全体は、次の形になります。

```python
from django.contrib.auth.models import User
from rest_framework import serializers

from snippets.models import Snippet


class SnippetSerializer(serializers.ModelSerializer):
    owner = serializers.ReadOnlyField(source="owner.username")

    class Meta:
        model = Snippet
        fields = ["id", "title", "code", "linenos", "language", "style", "owner"]


class UserSerializer(serializers.ModelSerializer):
    snippets = serializers.PrimaryKeyRelatedField(
        many=True, queryset=Snippet.objects.all()
    )

    class Meta:
        model = User
        fields = ["id", "username", "snippets"]
```

### 確認

次のコマンドが成功すれば、このステップは終わりです。

```bash
python manage.py check
```

## ステップ 4-5: 認証した利用者だけが変更できるようにする

公式ページのセクション: [Adding required permissions to views](https://www.django-rest-framework.org/tutorial/4-authentication-and-permissions/#adding-required-permissions-to-views)

### 目的

作成・更新・削除は認証した利用者だけにし、未ログインの利用者は読み取りだけにします。

### 作業

`tutorial/snippets/views.py` に、次の import を追加します。

```python
from rest_framework import permissions
```

`SnippetList` と `SnippetDetail` の両方に、次の指定を追加します。

```python
permission_classes = [permissions.IsAuthenticatedOrReadOnly]
```

### 確認

次のコマンドが成功すれば、このステップは終わりです。

```bash
python manage.py check
```

## ステップ 4-6: ブラウザ版 API にログインを追加する

公式ページのセクション: [Adding login to the Browsable API](https://www.django-rest-framework.org/tutorial/4-authentication-and-permissions/#adding-login-to-the-browsable-api)

### 目的

ブラウザで API を開いたときに、右上に「Login」が表示されるようにします。ログインすると、ブラウザからスニペットを作成できるようになります。

### 作業

`tutorial/tutorial/urls.py` の先頭に、次の import があることを確認します。

```python
from django.urls import path, include
```

`urlpatterns` の末尾に、次のパターンを追加します。

```python
urlpatterns += [
    path("api-auth/", include("rest_framework.urls")),
]
```

### 確認

開発用サーバーを起動し、ブラウザで `http://127.0.0.1:8000/snippets/` を開きます。右上に「Login」が表示されれば成功です。ステップ 4-1 で作ったユーザーでログインし、スニペットを作成できることを確認してください。

## ステップ 4-7: 所有者だけが更新と削除できるようにする

公式ページのセクション: [Object level permissions](https://www.django-rest-framework.org/tutorial/4-authentication-and-permissions/#object-level-permissions)

### 目的

読み取りは誰でもできても、更新と削除はスニペットを作成したユーザーだけにします。対象のオブジェクトごとに判定するため、独自の権限クラスを作ります。

### 作業

新しいファイル `tutorial/snippets/permissions.py` を作り、次の内容を書きます。

```python
from rest_framework import permissions


class IsOwnerOrReadOnly(permissions.BasePermission):
    """
    Custom permission to only allow owners of an object to edit it.
    """

    def has_object_permission(self, request, view, obj):
        # Read permissions are allowed to any request,
        # so we'll always allow GET, HEAD or OPTIONS requests.
        if request.method in permissions.SAFE_METHODS:
            return True

        # Write permissions are only allowed to the owner of the snippet.
        return obj.owner == request.user
```

`tutorial/snippets/views.py` に、次の import を追加します。

```python
from snippets.permissions import IsOwnerOrReadOnly
```

`SnippetDetail` の `permission_classes` を、次のものにしてください。

```python
permission_classes = [permissions.IsAuthenticatedOrReadOnly, IsOwnerOrReadOnly]
```

この時点の `snippets/views.py` 全体は、次の形になります。

```python
from django.contrib.auth.models import User
from rest_framework import generics
from rest_framework import permissions
from snippets.models import Snippet
from snippets.permissions import IsOwnerOrReadOnly
from snippets.serializers import SnippetSerializer, UserSerializer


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

ブラウザで自分が作ったスニペットの画面を開くと、PUT と DELETE が表示されます。別のユーザーでログインすると、表示されなくなります。

## ステップ 4-8: コマンドラインから認証して操作する

公式ページのセクション: [Authenticating with the API](https://www.django-rest-framework.org/tutorial/4-authentication-and-permissions/#authenticating-with-the-api)

### 目的

ブラウザのログインを使わず、コマンドラインから認証情報付きで作成できることを確認します。

### 作業

開発用サーバーを起動し、別ターミナルで仮想環境を有効化してから、確認します。

```bash
source .venv/bin/activate
http POST http://127.0.0.1:8000/snippets/ code="print(123)"
```

認証情報なしでは、エラーが返ります。次に、ステップ 4-1 で作ったユーザー `amy` で認証して作成します。パスワードはコマンドに書かず、表示されるプロンプトで入力します。

```bash
http -a amy POST http://127.0.0.1:8000/snippets/ code="print(789)"
```

`-a` にユーザー名だけを指定すると、HTTPie がパスワードの入力を促します。入力したパスワードは画面に表示されません。パスワードを `-a amy:パスワード` のようにコマンドに含めると、シェルの実行履歴や実行中のコマンド行に平文で残るため、ここでは書きません。

### 確認

認証なしの POST ではエラーが、認証ありの POST では `201` と `owner` が含まれるデータが返れば、このページは終わりです。サーバーは `Ctrl+C` で停止します。

次のページでは主キーではなく URL を使って関係を表示します。
