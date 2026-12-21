# 第13回 Webエンジニアリング演習 レポート
## 学籍番号
4724230
## GETの一覧表示と入力欄の無効化
route.ts にGETを実装し、サーバからTODOの一覧を取得できるようにした。
page.tsx ではfetchを使用して一覧を取得し、画面に表示した。また、AddTodoFormの入力欄にdisabledを指定して入力を無効化した。
## POSTによる追加の実装
以下の四つのファイルを変更した。
todos.ts　route.ts　page.tsx　AddTodoForm.tsx
createTodo関数を追加し、サーバの配列に新しいTODOを追加できるようにした。
POSTでは入力したタイトルをJSON形式で送信し、追加したTODOを受け取るようにした。DevToolsのNetworkでステータスコードが201であることを確認した。
## pageのState・Effect・関数Props
page.tsxでは、todos、loading、errorのStateを使用した。useEffectからGETを実行し、取得した一覧をStateへ入れた。
addTodoを関数PropsとしてAddTodoFormへ渡した。
<AddTodoForm onAdd={addTodo} />
POSTで返された1件のTODOをsetTodosでStateへ加え、一覧を更新した。
setTodos((current) => [...current, todo]);

## ボタン・Enter・再読み込みの確認
formのonSubmitで通常の画面遷移をpreventDefault()で止め、以下の2行を実装した。
await onAdd(title);
setTitle("");

await onAdd(title)で追加の完了を待ち、成功したらsetTitle("")で入力を空にするようにした。
追加したTODOが一覧に表示され、入力欄が空になることを確認した。また、再読み込み後のGETでも追加したTODOが取得できることを確認した。