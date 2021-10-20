このプラグインをインストールすると削除したIssueを復元することが出来ます。

## 使い方
1. 復元したいチケットがあるプロジェクトのActivityタブを開きます。
   ![procedure1](./images/procedure1.png)
1. SidebarのTrashed Issuesにチェックを入れてApplyを押すと、削除されたIssueが表示されます。
   ![procedure2](./images/procedure2.png)
1. 復元したいIssueのリンクをクリックして詳細画面を開きます。
   ![procedure3](./images/procedure3.png)
1. Restoreをクリックすると復元します。
   ![procedure4](./images/procedure4.png)

**Note:**

* subtasksが登録されたIssueを削除した場合、Parent taskとsubtasksのissuesをそれぞれ復元すると、Parentとsubtasksの繋がりも復元します。  
    * Parent taskを復元した場合に、勝手にsubtasksを復元する事はありません。
    * 同様に、subtaskを復元した場合に、勝手にParent taskを復元することはありません。
* Related issuesの繋がりは復元されません。