# はじめに
タスク管理にTrelloを使用し、ソースコード管理にGitHubを使用している。GitHubで作成したissueをTrelloに手で登録するのが面倒なため、GitHubのissue作成をトリガーにTrelloのカードを自動作成する仕組みを構築する方法を調査した。

# 手順
方針：[zapier](https://zapier.com/)を使用して、GitHubとTrelloを連携する。基本的には、[このページ](https://zapier.com/apps/github/integrations/trello)のテンプレートに従いワークフローを作成する。

1. GitHubとTrelloのユーザ名を合わせる

    GitHubのissueからTrelloのcardを作成する際、issueのassigneeをcardのassigneeとして設定するため、GitHubとTrelloのユーザ名を一致させておく必要がある。GitHubのユーザー名を変更するのは、他への影響が大きいと考えられるので、Trelloのユーザ名を変更する。[このページ](https://qiita.com/Tommydevelop/items/e26654447e43edd4286e#1-github%E3%81%AEusername%E3%81%A8trello%E3%83%A1%E3%83%B3%E3%83%90%E3%83%BC%E3%81%AE%E3%83%A6%E3%83%BC%E3%82%B6%E3%83%BC%E5%90%8D%E3%82%92%E5%AF%BE%E5%BF%9C%E3%81%95%E3%81%9B%E3%82%8B)を参考に、Trelloのユーザ名を変更し、GitHubのユーザ名と一致させる。

1. GitHub Issuesのラベル名をTrelloのラベルの色に変更する

    GitHubのissueからTrelloのcardを作成する際、issueのラベルから、cardのラベルが作成されるが、Trelloのcardのラベル名は色の名前になっているため、Trello側で付けたいラベルに合わせて、GitHub Issuesで使用するラベル名を色に変更する必要がある。例えば、Trelloで赤色をBugのラベルとして設定している場合は、GitHubでredという名前のラベルを作成し、issueにラベルを付ける必要がある。GitHub Issues側でラベルの可読性が下がるが、Descriptionでラベルの説明を記述することができる。このDescriptionはラベルにカーソルを合わせたときに表示されるため、ラベルの意味が全く理解できないという事態は避けられる。

1. GitHubのOrganizationのSettings > OAuth application policy > Third-party application access policyから、Application Access Restrictionsを無効にしておく。これが有効になっていると、zapierとOrganizationのリポジトリとの連携に失敗する。

1. [このページ](https://zapier.com/apps/github/integrations/trello)にアクセスし、Connect GitHub + Trelloをクリックする。

    ![image](https://user-images.githubusercontent.com/28249208/224492363-faa2c38e-6d28-4c0f-8eb2-b3cbca1b24f6.png)

1. "New Issue in GitHub", "Find Member in Trello", "Create Card in Trello"を組み合わせてワークフローを作成する。

    ![image](https://user-images.githubusercontent.com/28249208/224492587-005d37bf-18a7-46e0-b739-41e588b0a5e4.png)

1. New Issue in GitHubを以下の通りに設定する。

    ![image](https://user-images.githubusercontent.com/28249208/224493155-034f938b-afcf-4ffe-86a9-1e3c494f71ed.png)

1. Find Member in Trelloを以下の通りに設定する。

    ![image](https://user-images.githubusercontent.com/28249208/224493190-7a982d97-e05b-44f9-9e51-60ab09e3585f.png)

1. Create Card in Trelloを以下の通りに設定する

    ![image](https://user-images.githubusercontent.com/28249208/224493246-b7ff15b0-3f4a-4ed9-9fef-4dd66c81f73d.png)

1. テストを実行し、Trelloのカードが作成されることを確認する。

# Github IssuesとTrelloの運用
- バグ修正や新機能開発など、コード変更が伴うタスクはGitHub Issuesでissueを作成する。issueからcardへ引き継げる情報は、asignee, labal, milestoneのdue dateである。
- issueから作成されたcardを使用して、日々のタスク管理を行う
- 作成されたcardにissueのリンクを追加するには、cardの"Power-Up"からGitHubを選択し、"Issueを作成"から、対象のissueを選択する

    ![image](https://user-images.githubusercontent.com/28249208/224494311-90d0c309-ecb5-4a41-9649-65dc6f4d2fa5.png)
- Trelloでcardのstatusを完了にしたら、Issueをcloseして、developブランチへのプルリクエストを実施する