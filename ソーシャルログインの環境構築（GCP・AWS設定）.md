# GCP・AWS設定

Googleソーシャルログインを実装するためにAWS、GCPの環境を構築する必要があります。

流れとしては下記です。
1. Amplifyの初期設定をする。(amplify configure、amplify initおよびamplify pushが済んでいる。）
2. GCPの設定をする。（認証情報を作成し、クライアントID・クライアントシークレットを入手する。
3. AmplfyにGCPで作成した情報を反映し、ソーシャルログイン後のリダイレクトURIを取得する。
4. GCPにリダイレクトURIを反映する。

現状GCPの設定が個人のアカウントで設定されてしまっているため、
再度設定し直していただく必要があります。

* 手順について

https://docs.amplify.aws/lib/auth/social/q/platform/js/

https://ui.docs.amplify.aws/react/connected-components/authenticator#quick-start→Amplfyでのソーシャルログイン実装の公式ドキュメントです。基本的にはこれに沿って進めていただければ問題ないかと思います。

https://www.youtube.com/watch?v=8KwZNn56F78
→動画で説明されているものです。
　流れを把握するにはこちらがわかりやすいかもです。


他の人
isatall CLI -g 
amplify configure
amplify init
pull