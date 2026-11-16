# 第8回 Webエンジニアリング演習 レポート
## 学籍番号
4724230

## コンポーネント構成
App.tsxからTodoList.tsxを呼び出し、
TodoList.tsxからTodoItem.tsxを呼び出すようにした。

## `TodoItem`のProps型
TodoItemProps型を定義し、Todo型のtodoをPropsとして受け取るようにした。

## 期限あり・なしの画面確認結果
期限があるTODOだけ日付を表示し、期限が過ぎている場合は赤文字で表示
されることを確認できた。
