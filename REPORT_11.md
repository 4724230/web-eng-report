# 第11回 Webエンジニアリング演習 レポート
## 学籍番号
4724230
## ServerとClientの分担図
Server ComponentであるTodosPage、TodoList、TodoItemは、
TODO一覧の表示を担当する。
Client ComponentであるAddTodoFormとToggleButtonは、
文字入力やクリックなどの操作を担当する。

## Propsの型と境界を置いた理由
ToggleButton

type ToggleButtonProps = {
  id: number;
  completed: boolean;
};

TodoItemからToggleButtonへPropsを渡した。

<ToggleButton id={todo.id} completed={todo.completed} />

idに一時的に文字列を渡すことで、
TypeScriptが型の不一致を検出することを確認した。
## 入力とクリックの確認
AddTodoFormのコード
const [title, setTitle] = useState<string>("");

文字を入力すると「入力中」の表示が変化し、
ページを再読み込みすると入力内容が消えることを確認した。

ToggleButtonのコード
<button onClick={() => console.log(id)}>
  {completed ? "未完了にする" : "完了にする"}
</button>

1件目と2件目のボタンをクリックすると、
ブラウザのConsoleにそれぞれ1と2が表示された。
また、完了状態に応じてボタンの文言が変化することを確認した
