*This project has been created as part of the 42 curriculum by ytokunag.*

# Born2beRoot

## Description

Born2beRootは、仮想マシン上にLinuxサーバーを構築し、システム管理の基礎を学ぶ42の課題です。OSのインストールに加え、暗号化されたLVM、ユーザー管理、パスワードポリシー、sudo、SSH、ファイアウォール、定期監視を設定します。GUIを導入しない最小構成のサーバーを目指しました。

### 使用環境

| 項目 | 構成 |
| --- | --- |
| ホストOS | Ubuntu |
| 仮想化ソフト | Oracle VirtualBox |
| ゲストOS | Debian 13 (Trixie), amd64 |
| 仮想メモリ / vCPU | 2 GB / 2 |
| 仮想ディスク | 30 GB（VirtualBoxの設定値） |
| ホスト名 | `ytokunag42` |
| 一般ユーザー | `ytokunag` |

### OSの選択理由：Debian

Debianを選んだ理由は、APTによるパッケージ管理が分かりやすく、公式ドキュメントが豊富で、最小構成のサーバーを学ぶのに適していると考えたためです。Rocky Linuxもサーバー用途で有力ですが、今回はDebianとAppArmor、UFWの組み合わせで構築しました。

### 主な設計・設定

**ディスク構成**

- `/boot`：約1 GB、ext4（起動用、暗号化LVMの外）
- 暗号化領域：LUKSで保護した領域の内部にLVMを作成
- `/`：約8.6 GB、ext4（LVM）
- `/home`：約20.9 GB、ext4（LVM）
- `swap`：約1.6 GB（LVM）

**セキュリティとユーザー管理**

- `root` と一般ユーザー `ytokunag` を作成し、一般ユーザーを `sudo` と `user42` グループへ追加
- パスワードの最大有効期限30日、変更間隔の最小値2日、失効7日前の警告を設定
- パスワードを10文字以上とし、英大文字・英小文字・数字を各1文字以上要求。4文字以上の同一文字連続とユーザー名の使用を禁止し、一般ユーザーの変更時は旧パスワードとの差異も要求
- `sudo` の認証試行を最大3回に制限し、TTY必須・実行ログと入出力ログ・安全なコマンド検索パスを設定
- SSHはTCPポート`4242`で待ち受け、rootからのSSHログインを禁止
- UFWは外部からの通信を原則拒否し、TCP `4242` のみ許可
- AppArmorを有効化し、起動時にも動作するよう設定

**監視**

`/usr/local/bin/monitoring.sh` をBashで作成しました。OS・カーネル、物理CPU数、vCPU数、RAM・ディスク・CPU使用率、最終起動日時、LVM、TCP接続数、ログインユーザー数、IP・MACアドレス、sudo実行回数を表示します。rootのcronから起動時と10分ごとに実行し、`wall` を使ってログイン中の端末へ通知します。

### 技術比較

| 比較 | 主な違い | 今回の選択理由 |
| --- | --- | --- |
| Debian / Rocky Linux | Debianは`apt`/`dpkg`、Rockyは`dnf`/RPMを中心に管理。どちらもサーバー用途に使える | Debianの学習資料とパッケージ管理に慣れやすいため |
| AppArmor / SELinux | AppArmorは主にファイルパスに基づく制御、SELinuxはラベルに基づく制御 | Debianと組み合わせやすいAppArmorを採用 |
| UFW / firewalld | UFWはシンプルな許可・拒否ルールが扱いやすく、firewalldはゾーンによる管理に対応 | SSH用ポートだけを開く構成を簡潔に管理するためUFWを採用 |
| VirtualBox / UTM | VirtualBoxはUbuntuなどでも利用できる仮想化ソフト、UTMは主にApple製プラットフォーム向け | ホストOSがUbuntuのためVirtualBoxを採用 |

## Instructions

### 起動とログイン

1. Ubuntu上のVirtualBoxで `Born2beRoot` 仮想マシンを起動します。
2. 起動時にディスク暗号化のパスフレーズを入力します。
3. ログイン画面から一般ユーザー `ytokunag` でログインします。

この課題はOS・サーバー設定を行うため、通常のアプリケーションのようなコンパイル手順はありません。

### SSH接続（Ubuntuホストから）

VirtualBoxのNATポートフォワーディングにて、ホスト `127.0.0.1:4242` からゲストのTCP `4242` に転送するルールを設定した場合、Ubuntuのターミナルから次のコマンドで接続できます。

```bash
ssh -p 4242 ytokunag@127.0.0.1
```

### 設定・動作確認

Debianゲスト内で次のコマンドを使用できます。

```bash
# ユーザーの所属グループ
id ytokunag

# sudo設定の構文とファイル権限
sudo visudo -c

# SSHの待受ポートとrootログイン設定
sudo ss -tlnp | grep ':4242'
sudo sshd -T | grep permitrootlogin

# UFW、AppArmor、cronの状態
sudo ufw status verbose
sudo systemctl is-active apparmor cron ssh

# パスワード有効期限
sudo chage -l ytokunag

# 監視スクリプトを手動実行
sudo bash /usr/local/bin/monitoring.sh

# 全端末に監視情報を通知
sudo bash -c '/usr/local/bin/monitoring.sh | wall'

# rootのcron設定を確認
sudo crontab -l
```

cronの登録内容は、起動時の`@reboot`と10分ごとの`*/10 * * * *`です。評価時に一時停止が必要な場合は、cron設定を確認した上で変更し、後から元に戻せるようにします。

## Resources

### 参考資料

- [Debian Documentation](https://www.debian.org/doc/)
- [Debian Administrator's Handbook](https://www.debian.org/doc/manuals/debian-handbook/)
- [Debian Manual Pages](https://manpages.debian.org/)（`sudoers`、`chage`、`crontab`、`sshd_config`など）
- [Debian Wiki: AppArmor](https://wiki.debian.org/AppArmor)
- [Oracle VirtualBox User Manual](https://www.virtualbox.org/manual/)
- [GNU Bash Manual](https://www.gnu.org/software/bash/manual/)
- Born2beRoot課題文（Version 5.2）

### AIの使用について

ChatGPTを、課題要件の理解、構築手順の整理、設定ファイルやコマンドの意味の説明、エラー時の原因調査、`monitoring.sh`の実装補助、READMEの草案作成に使用しました。特に、sudoの設定ファイル権限、パスワードポリシー、cronによる通知、CPU使用率のテストについて相談しました。実際の設定・コマンド実行・動作確認は仮想マシン上で行いました。

## Submission Notes

提出対象はGitリポジトリ直下の `README.md` と `signature.txt` です。仮想マシン本体や仮想ディスク（`.vdi`）はGitに追加しません。`signature.txt` には、提出に使用する仮想ディスクのSHA-1ハッシュを記録します。仮想マシンを再起動すると署名が変わる可能性があるため、提出直前に再確認します。
