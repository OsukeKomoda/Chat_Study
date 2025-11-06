# コントリビューションガイドライン / Contributing Guidelines

Chat Studyプロジェクトへの貢献に興味を持っていただき、ありがとうございます！

Thank you for your interest in contributing to the Chat Study project!

## 🤝 貢献方法 / How to Contribute

### 1. Issue を作成 / Create an Issue

バグを見つけた場合や新機能の提案がある場合は、まずIssueを作成してください。

If you find a bug or have a feature suggestion, please create an Issue first.

### 2. フォーク & クローン / Fork & Clone

```bash
# リポジトリをフォーク
# Fork the repository

# クローン
git clone https://github.com/YOUR_USERNAME/Chat_Study.git
cd Chat_Study
```

### 3. ブランチを作成 / Create a Branch

```bash
# 機能追加の場合
git checkout -b feature/your-feature-name

# バグ修正の場合
git checkout -b fix/your-bug-fix
```

### 4. 変更を加える / Make Changes

- コードスタイルガイドに従ってください
- テストを追加してください
- コミットメッセージは明確に書いてください

Follow the code style guide, add tests, and write clear commit messages.

### 5. テスト / Testing

```bash
# テストを実行
flutter test

# コード分析
flutter analyze
```

### 6. プルリクエスト / Pull Request

変更をプッシュして、プルリクエストを作成してください。

Push your changes and create a pull request.

## 📝 コードスタイル / Code Style

- Dartの公式スタイルガイドに従う
- `analysis_options.yaml`の設定に準拠
- 適切なコメントを記述
- 変数名・関数名は英語で記述

Follow the official Dart style guide, comply with `analysis_options.yaml`, write appropriate comments, and use English for variable/function names.

## ✅ コミットメッセージ / Commit Messages

明確で分かりやすいコミットメッセージを心がけてください：

Write clear and understandable commit messages:

```
feat: 新機能の追加
fix: バグ修正
docs: ドキュメントの更新
style: コードスタイルの修正
refactor: リファクタリング
test: テストの追加・修正
chore: その他の変更
```

## 🐛 バグレポート / Bug Reports

バグレポートには以下を含めてください：

- 問題の説明
- 再現手順
- 期待される動作
- 実際の動作
- 環境情報（OS、Flutterバージョンなど）

Bug reports should include:
- Problem description
- Steps to reproduce
- Expected behavior
- Actual behavior
- Environment information (OS, Flutter version, etc.)

## 💡 機能リクエスト / Feature Requests

機能リクエストには以下を含めてください：

- 機能の詳細な説明
- ユースケース
- 期待される動作
- 可能であればモックアップやスクリーンショット

Feature requests should include:
- Detailed feature description
- Use cases
- Expected behavior
- Mockups or screenshots if possible

## 📜 ライセンス / License

貢献したコードはMITライセンスの下で公開されます。

Contributed code will be published under the MIT License.

## ❓ 質問 / Questions

質問がある場合は、GitHubのIssueで気軽に聞いてください！

If you have questions, feel free to ask in GitHub Issues!
