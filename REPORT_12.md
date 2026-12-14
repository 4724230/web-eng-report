# 第12回 Webエンジニアリング演習 レポート
## 学籍番号
4724230
## Promiseとawaitの役割
Promiseは、後で得られる結果を表し、awaitは、Promiseの結果を受け取るまで、その関数の続きを待つという役割を持つ
コード　　const todos = await getTodos();
1.5秒の待ち時間を設定し、その後にTODOの一覧が表示されることを確認した。
## 4状態と表示ファイルの対応
待機　　　loading.tsx　　TODOを読み込み中...と表示された。
一件以上　page.tsx　　　　2件のTODOが表示された。
０件　　　page.tsx　　　　登録されているTODOはない。と表示された。
失敗　　　error.tsx　　　エラーの案内と再試行ボタンが表示された。
## 0件表示の実装と確認
追加したコード
{todos.length === 0
  ? <p>登録されているTODOはない。</p>
  : <TodoList todos={todos} />}

結果
登録されているTODOはない。と表示された。
