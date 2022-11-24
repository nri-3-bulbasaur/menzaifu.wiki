# GCP・AWS設定

Googleソーシャルログインを実装するためにAWS、GCPの環境を構築する必要があります。

流れとしては下記です。
1. Amplifyの初期設定をする。(amplify configure、amplify initおよびamplify pushが済んでいる。）
2. GCPの設定をする。（認証情報を作成し、クライアントID・クライアントシークレットを入手する。
3. AmplfyにGCPで作成した情報を反映し、ソーシャルログイン後のリダイレクトURIを取得する。
4. GCPにリダイレクトURIを反映する。

現状GCPの設定が個人のアカウントで設定されてしまっているため、
再度設定し直していただく必要があります。

* Amplify初期設定手順　<br>

gitからクローン後下記コマンドの打鍵をよろしくお願いします。　<br>
Amplifyの設定もGitのようにローカル・リモートで管理されており、　<br>
リモートの設定をローカルに反映させる作業となります。　<br>
$ npm install -g @aws-amplify/cli　　　<br>
$ amplify configure　　<br>
$ amplify init　　<br>
$ amplify pull　　<br>

* ソーシャルログイン設定手順（GCP〜AWSの設定まで）　<br>

（環境設定手順）　　<br>
https://docs.amplify.aws/lib/auth/social/q/platform/js/  
（UI設定、ソース修正手順）　<br>
https://ui.docs.amplify.aws/react/connected-components/authenticator#quick-start    
→Amplfyでのソーシャルログイン実装のドキュメントです。　<br>
基本的にはこれに沿って進めていただければ問題ないかと思います。 

 ＞amplify add auth     ## "amplify update auth" if already configured　　

　上記の部分についてはすでに実施済みのため”amplify update auth”の打鍵をよろしくお願いします。

※注１　<br>
[Authorized domains] (承認済みドメイン) には、「amazoncognito.com」と入力します。
重要: このドメインを入力する必要があります。入力しないと、後で OAuth クライアント ID を作成するときに [Amazon Cognito ドメイン](https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-pools-domain.html)を使用できなくなります。

※注２　<br>
GCPにてOAuth 同意画面を設定する際　<br>
Google API コンソールの左側のナビゲーションペインで、[OAuth consent screen] (OAuth 同意画面) を選択した後　　<br>
[Authorized domains] (承認済みドメイン) には、「amazoncognito.com」と入力します。　　<br>
このドメインを入力する必要があります。入力しないと、後で OAuth クライアント ID を作成するときに [Amazon Cognito ドメイン]　　<br>(https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-pools-domain.html)を使用できなくなります。　　<br>

（参考）
https://qiita.com/takeshi_hirosue/items/1c32e43816ea1d6a204d　　<br>
→Qiitaの日本語記事です。　<br>
　同様の流れで実装されています。

https://www.youtube.com/watch?v=8KwZNn56F78  
→動画で説明されているものです。　<br>
　流れを把握するにはこちらがわかりやすいかもです。 