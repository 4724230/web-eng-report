# 第10回 Webエンジニアリング演習 レポート
## 学籍番号
4724230
## URLとファイルの対応
Next.jsのApp Routerでは、appフォルダ内のフォルダ名とpage.tsxによってURLと表示するページが対応する。

| URL | ファイル |
| --- | --- |
| / | app/page.tsx |
| /about | app/about/page.tsx |
| /todos | app/todos/page.tsx |

TODOページを以下のコードで作成した。

```tsx
export default function TodosPage() {
    return (
        <main>
            <h1>TODO</h1>
            <p>今後、このページにTODO一覧を作成する。</p>
        </main>
    );
}
```

/todosを直接開くことで、TODOページが表示されることを確認した。
## layoutとchildrenの役割
layout.tsxは各ページに共通する外枠を定義するファイルで、childrenは各ページの表示内容を受け取り、共通レイアウトの中に表示する役割を持つ。

```tsx
<nav>
    <Link href="/">Home</Link>
    <Link href="/about">About</Link>
    <Link href="/todos">TODO</Link>
</nav>
```

共通レイアウトにナビゲーションを設定することで、各ページで同じナビゲーションが表示されることを確認した。

## 3ページの動作確認
Home、About、TODOの3ページを作成した。
トップページには以下のリンクを追加した。

```tsx
<Link href="/todos">TODOページへ</Link>
```

動作結果
- Home：Web Engineering TODOの見出しと説明文が表示された。
- About：このアプリについての説明文が表示された。
- TODO：TODOの見出しと説明文が表示された。
- 共通ナビゲーションから各ページへ移動できた。

- ```text
Route (app)
┌ ○ /
├ ○ /_not-found
├ ○ /about
└ ○ /todos
```
