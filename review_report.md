# Review Report

**Draft**: AIが自分自身を改善する時代に、人間に残された仕事とは
**Reviewer**: Writing Reviewer (fresh eyes)
**Date**: 2026-03-27
**Channel**: note.com

---

## Overall Assessment

The draft is well-structured, flows naturally from introduction to argument, and largely matches the田村清人 voice. It is close to publishable but requires one mandatory factual correction (the ChatGPT claim is absent from the final draft — see Factual Issues for what was actually found) and a handful of targeted improvements to sharpen the hook, deepen the contrast structure, and tighten a passage that slips into lecture mode. Minor edits only; no structural rework needed.

---

## Checklist Results

**[PASS] 冒頭で問いかけまたはフックがあるか**
The opening note-box ("このnoteについて") is an effective orienting device for note.com readers. The title itself — "人間に残された仕事とは" — functions as an implicit question. The hook lands. One caveat: the first body section opens with a biography rather than a question or scene; see Specific Improvements #1 for a small fix that could make the article grab harder before the Karpathy intro.

**[PASS] 専門用語に補足説明があるか**
"AutoResearch," "目的関数," "ゴールフレーマー," "Liquid," and "テンプレート言語" all receive inline explanations. The plain-language writing is consistently accessible. No jargon is left hanging.

**[PASS] 具体例（企業名、人物名）が含まれているか**
Andrej Karpathy, OpenAI, Tesla, Eureka Labs, Shopify, Tobi Lütke, Fei-Fei Li, and Notta are all named. The Shopify / Liquid example is concrete and quantified (53% speed, 61% memory reduction, ~120 experiments). Strong pass.

**[NEEDS WORK] 短文と中程度の文が交互に配置されているか**
The rhythm is mostly good, but one section — "「作る力」から「決める力」へ" — runs three medium-to-long sentences back to back without a short-sentence break, which slows the pace right at the article's argumentative heart. See Specific Improvements #2.

**[PASS] 締め方で読者に考える余地を残しているか**
The closing question ("あなたの仕事において、「良い」の基準を決めているのは誰でしょうか") and the following metaphor of an AI running through a goalless maze both invite reflection effectively. The ending does not preach; it opens a door and steps back. Strong pass.

**[NEEDS WORK] 対比構造を活用しているか**
The "作る力 vs. 決める力" contrast is excellent, as is "テイストメーカー vs. ゴールフレーマー." However, the piece misses the most natural contrast available to this author: before AutoResearch, the author's team iterated on content quality manually; now they are experimenting with automating it. That personal before/after contrast is introduced in one sentence ("自分自身も、AutoResearchを読んで触発され…") but dropped immediately. Expanding it would strengthen the対比構造 and add authenticity. See Specific Improvements #3.

**[NEEDS WORK] 一方的にならないよう問いかけを含んでいるか**
The closing question is strong. However, the middle sections — particularly "「作る力」から「決める力」へ" and the Notta example — are mostly declarative. A single reader-facing question midway through ("でも、あなた自身はどうでしょうか" style) would break the lecture tone that briefly surfaces in those sections. See Specific Improvements #4.

---

## Specific Improvements

### 1. Opening — First body section opens flat

**Location**: Section "Andrej Karpathyという人," first sentence.

**Issue**: The article's note-box is a good orientation, but the first body paragraph opens immediately with "まず、このAutoResearchを作ったAndrej Karpathyが何者か、少しだけ紹介させてください。" This is a meta-announcement ("let me introduce X") rather than a hook. It slightly deflates the momentum established by the title and note-box.

**Suggested rewrite**:
> 「人間が寝ている間に、AIが700回の実験を自走している」——そんなことが今、本当に起きています。その仕掛けを作ったのが、Andrej Karpathyという人物です。

This pulls the dramatic detail (which currently sits buried in section 2) up to the opening, then introduces the biography as a natural follow-on. The section header "Andrej Karpathyという人" can remain unchanged.

---

### 2. Sentence rhythm — Consecutive long sentences in the core argument

**Location**: Section "「作る力」から「決める力」へ," paragraph starting "ということは、これから価値が高くなるのは…"

**Issue**: The sentence "ということは、これから価値が高くなるのは、「文章を上手く書ける」「コードを速く書ける」「美しいUIを思いつける」ことだけではなくなってきます。もちろんそれらのスキルが無価値になるわけではありませんが。代わりに問われるのは…" runs three substantive sentences together without a short-sentence pause. The style guide calls for short sentences for emphasis, especially at argumentative peaks.

**Suggested rewrite**:
> ということは、これから価値が高くなるのは「コードを速く書ける」「文章が上手い」だけではなくなってきます。もちろん、それらは引き続き大切なスキルです。でも、それだけでは足りなくなる。
>
> 代わりに問われるのは…

The standalone short sentence "でも、それだけでは足りなくなる。" creates the rhythmic pause the style guide requires and adds emphasis to the transition point.

---

### 3. Contrast structure — Personal before/after dropped too quickly

**Location**: Section "この発想が、AI以外の世界にも広がっている," paragraph starting "自分自身も、AutoResearchを読んで触発され…"

**Issue**: The author mentions building a content-quality automation tool but does not follow through with what actually changed. The natural "before (manual)/after (automated)" contrast — which would embody the article's thesis — is left implicit. This is the one place in the piece where the author has firsthand experience, so it is also the most persuasive.

**Suggested rewrite**:
> 自分自身も、AutoResearchを読んで触発され、Nottaのブログ記事やSNSコンテンツの品質改善を自動化するツールを試作してみました。以前は「これでどうか」と人間がサンプルを見て判断していた工程を、AI自身に評価基準を与えて自走させる形に変えたのです。やってみると、改善の速度が体感で倍以上になった。と同時に、「評価基準の言語化が甘いと、AIは全力で間違った方向に走る」ということも、痛いほどわかりました。

This expands the personal example to show both sides of the contrast, which directly foreshadows the "ゴールフレーマー" argument.

---

### 4. Reader-facing question — Middle sections are too declarative

**Location**: Section "Nottaの文字起こしで考えると," closing paragraph (starting "AIが文字起こしの品質を自律的に改善しようとしても…").

**Issue**: The Notta section ends with a declarative statement: "私たちが明確に持っていることが必要だと考えています。" This is the author's conclusion, not an invitation. The style guide specifically requires that the author avoid being one-sided ("一方的にならないよう問いかけを含んでいるか"), and at this point in the article there has been no mid-body reader question.

**Suggested rewrite** (replace the final sentence of that paragraph):
> だからこそ、ユーザーが求める「そのまま使えるもの」を本当に届けるためには、状況に応じた目的関数の設計を、私たちが明確に持っていることが必要だと考えています。あなたが日々使うツールにおいても、同じことが言えるかもしれません——「何の精度を上げてほしいか」を、あなたはAIに伝えられていますか？

---

## Factual Issues

### Cross-check result: The ChatGPT claim does NOT appear in the draft

The fact-check report flags a load-bearing contradicted claim: "Karpathy was involved in the early versions of ChatGPT." After careful reading, this claim is NOT present in the published draft. The draft correctly states only that Karpathy "2023年にOpenAIへ復帰してGPT-4の改善に携わった" — which is consistent with the fact-check's suggested fix.

**No action needed on the ChatGPT claim.**

### Line 14 — ImageNet image count

**Claim in draft**: "14,000万枚の画像データベース「ImageNet」"
**Fact-check status**: The fact-check verifies ImageNet as "14M+ labeled images" (1,400万枚以上).

**Issue**: "14,000万枚" = 140 million, not 14 million. The draft has an extra zero. The correct Japanese rendering of 14M is "1,400万枚."

**Required fix** (line 14):
> Change: `14,000万枚の画像データベース「ImageNet」`
> To: `1,400万枚以上の画像データベース「ImageNet」`

This is a load-bearing factual error. ImageNet at 140 million images would be a significantly different claim from the verified 14 million.

### Line 16 — Tesla tenure dates

**Claim in draft**: "2017年から2022年まではTeslaのAI責任者として"
**Fact-check**: "Director of AI from June 2017 to July 2022." The draft says simply "2022年まで" without noting July; this is acceptable rounding and not an error. No change needed.

### Minor: AutoResearch line count

**Claim in draft**: "約630行のPythonコード" (line 26).
**Fact-check**: Verified as ~630 lines. This is correct — the draft already uses the precise figure. Pass.

---

## Strengths

- **The "ゴールフレーマー vs. テイストメーカー" distinction is the article's most original contribution.** It is clearly argued, the terms are defined, and the contrast is memorable. This section should not be shortened.

- **The Notta transcription accuracy example is excellent.** Breaking down "precision" into context-dependent definitions (verbatim solo speech vs. speaker attribution in meetings vs. sales vs. brainstorm) is the clearest and most convincing illustration of the article's core claim. It makes an abstract argument concrete and personal.

- **The Shopify / Liquid example is well-chosen and quantified.** Naming Tobi Lütke, providing the specific metrics (53%, 61%, ~120 experiments), and explaining what Liquid is — all within a single paragraph — is efficient, credible, and accessible.

- **The tone is consistently on-brand for 田村清人.** The piece avoids both hype and pessimism. Phrases like "やってみると、「確かにこれは使える」という感触がありました" and "一長一短の中で決め続けること" carry the right balance of warmth and intellectual honesty called for in the style guide.

- **The note-box opening ("このnoteについて") is well-suited to note.com format.** It signals the author's perspective upfront and lowers the barrier for non-AI readers, which is the stated intent.

- **The closing metaphor ("ゴールのない迷路をAIに走らせているようなもの") is vivid and non-preachy.** It earns its place as the final image.
