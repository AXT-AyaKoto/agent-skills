# AXT-AyaKoto/agent-skills

綾坂ことが自作したAgent Skillsです。

## License

2026- (c) Ayasaka-Koto.  
This is released under [the MIT License](./LICENSE).

> [!NOTE]
> Skillsの文章自体はMIT Licenseですが、そのSkillsを使って作成されたものについては著作権・著作隣接権の行使を行いません。ご利用は自由にどうぞ。

## Usage

[`skills` CLI](https://github.com/vercel-labs/skills)でインストールできると思います。

```sh
vp dlx skills add AXT-AyaKoto/agent-skills
```

## Contribution

Pull Requestは受け付けていません。  
[Issues](https://github.com/AXT-AyaKoto/agent-skills/issues)は一応開けておきますがそんなに積極的には対応しないのでよろしくお願いします。

---

## Skills' Introduction

トークン数の計測は[トークナイザー実験場 (ImosLab)](https://imoz.jp/tokenizer/index.html)・[Google AI Studio](https://aistudio.google.com/)を使用しています。

### `use-github-cli`

GitHubを使いたいならGitHub `gh` CLIを使え！というSkillです。

- Install: `vp dlx skills add AXT-AyaKoto/agent-skills --skill use-github-cli`
- Token Count: 974 tokens (GPT-4o〜6) / 1,018 tokens (Gemini 4) / 1,438 tokens (Claude 4.7〜5)

### `write-human-friendly-explainer-docs`

技術記事・仕様書・設計書など、「人間が読む説明系文章」の書き方を綾坂ことのそれに少し似せるためのSkillです。

- Install: `vp dlx skills add AXT-AyaKoto/agent-skills --skill write-human-friendly-explainer-docs`
- Token Count: 1,428 tokens (GPT-4o〜6) / 1,513 tokens (Gemini 4) / 2,278 tokens (Claude 4.7〜5)
