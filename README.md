# security-app-practice

## 概要
COACHTECH 教材 Tutorial 10-6「Webセキュリティ ハンズオン」で作成した成果物です。
お問い合わせフォームを作成し、CSRF保護やXSS対策などの基本的なWebセキュリティについて学習しました。

## 使用技術
- PHP 8.x
- Laravel 10.x
- CSRF 保護（`@csrf`）、XSS 対策（Blade の自動エスケープ）

## 学んだこと
- @csrfによって不正なフォーム送信を防止できること
- Bladeの自動エスケープによりXSS攻撃を防げること
- Webアプリケーションでは機能実装だけでなくセキュリティ対策も重要であること

## 動作確認
1. Dockerコンテナを起動、./vendor/bin/sail up -d
2. ブラウザで http://localhost/contact にアクセスする
3. 名前、メールアドレス、メッセージを入力して送信する
4. 送信完了画面に入力内容が表示されることを確認する
5. メッセージ欄に <script>alert('XSS')</script> を入力して送信する
6. スクリプトが実行されず、文字列として表示されることを確認する

