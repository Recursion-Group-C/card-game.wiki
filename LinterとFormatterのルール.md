# リンタ、フォーマッタの設定

## フロントエンド

コーディング規約のベースは[JavaScript Standard Style](https://github.com/standard/standard)に従う。TS にも対応している。  
airhub は TS は対応が不十分らしい。-> [コーディング規約比較](https://maku.blog/p/avssq37/)

また、husky と lint-staged を使用することで、コミット時に自動で linter と formatter を実行する。

### パッケージ一覧

| npm パッケージ名          | 概要                                                                                |
| ------------------------- | ----------------------------------------------------------------------------------- |
| eslint                    | eslint の本体                                                                       |
| prettier                  | prettier の本体                                                                     |
| eslint-config-prettier    | ESlint と Prettier を併用するために必要な ESLint の共有可能な設定                   |
| @typescript-eslint/parser | ESLint と TypeScript のコードをを解釈できるようにするための ESLint のカスタムパーサ |
| eslint-plugin-react       | React や JSX のためのルールが実装されている ESLint プラグイン                       |
| eslint-plugin-react-hooks | React Hooks のためのルールが実装されている ESLint プラグイン                        |
| husky                     | Git hooks Git コマンドの前後に任意のスクリプトを実行するためのツール                |
| lint-staged               | Git のコミット前に特定のファイルに対して指定したタスクを実行することができるツール  |

## バックエンド

ランタイムを決定次第、詳細を決定する。<br>
Node.js を使用する場合には、フロントエンドと同様に ESLint + Prettier の構成。<br>
Deno を使用する場合には、デフォルトでリンタとフォーマッタが組み込まれている。

## 参考

- https://zenn.dev/longbridge/articles/ae3aa36cf17d73
- https://qiita.com/mu-suke08/items/43a492fda5cd71a31506
- https://github.com/jsx-eslint/eslint-plugin-react/issues/1955
- https://walking-succession-falls.com/%E6%B7%B1%E3%81%84%E3%83%87%E3%82%A3%E3%83%AC%E3%82%AF%E3%83%88%E3%83%AA%E9%9A%8E%E5%B1%A4%E3%81%ABhuskey%E3%82%92%E9%81%A9%E7%94%A8%E3%81%99%E3%82%8B%E5%A0%B4%E5%90%88%E3%81%AE%E6%89%8B%E9%A0%86/
