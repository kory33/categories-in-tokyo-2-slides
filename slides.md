---
marp: true
theme: neobeam-embracket
math: katex
---

<style>
li[data-bespoke-marp-fragment="inactive"] {
  opacity: 0.15;
  visibility: visible;
}

li[data-bespoke-marp-fragment="inactive"]
li[data-bespoke-marp-fragment="inactive"] {
  /* inactive bullet point inside another inactive bullet point
     should have opacity 1 */
  opacity: 1.0;
}

li[data-bespoke-marp-fragment="active"] {
  opacity: 1;
}

span.footnote {
  color: #55f;
}

blockquote {
  /* extend quote to the right */
  max-width: 98%;
}

/* When a bullet list starts with a - followed by *'s (to *not hide* the first element in the slide show),
   Marps creates two distinct <ul> elements, leaving a margin between them (hence breaking the flow).
   We kill the bottom margin in such a case. */
#amalgamating-uls-container > ul {
  margin-bottom: 0px;
}

/* 出典: https://nanos.jp/pasteldays/novel/13/135/ */
.old-paper {
  margin: 10px;
  background-color: hsl(45, 100%, 95%);
  box-shadow: 2px 2px 3px rgba(0, 0, 0, .4), 0px 0px 30px hsl(35, 100%, 30%) inset;
  padding: 30px 50px;
  color: hsl(35, 100%, 15%);
  font-family: 'Times New Roman', Times, serif, 'Source Han Serif JP', 'Yu Mincho', 'MS PMincho';
}

</style>

<!-- _class: title -->
<!-- paginate: skip -->

# 私見：関数型プログラマには、自然変換より前に<br />&nbsp;&nbsp;随伴について話すべきではなかろうか

## Ryosuke Kondo ([@Kory__3](https://twitter.com/Kory__3))

> Categories in Tokyo 第2回集会 
> 2026/02/07 （一日目）

<br>

> <span style="font-size: 90%">スライドソース & トークスクリプト： [https://github.com/kory33/categories-in-tokyo-2-slides](https://github.com/kory33/categories-in-tokyo-2-slides)</span>
> <span style="font-size: 70%">with help of Inkscape芸・Markdown+HTML+CSS調整芸 by <a href="https://github.com/hsjoihs">@hsjoihs</a> & <a href="https://github.com/lemoncmd">@lemoncmd</a></span>

<!-- SPEAKER NOTE:
        普段の発表では、別に自分の identity を出す必要が無いと思っているので自己紹介をしないがちなんですが、
        今回の発表の内容は、発表者がどういう人なのかにそれなりに依存すると思うので、自己紹介から始めます。
-->

---

<!-- paginate: true -->
<!-- header: '自己紹介' -->
<!-- footer: '**Categories in Tokyo #2**' -->

<div style="margin: 0 auto;width: 80%;">
<img src="./materials/life_of_Kory_upper_half.png" style="width: 100%; max-width: 100%" />
</div>

<!-- SPEAKER NOTE: 元々、圏論を学ぼうと思ったのは数学科の講義を受けるよりも一、二年ほど前のはずで、エフェクト付き計算の表示的意味論について学ぼうとしたときに、参考にしようとした文献がことごとく圏の言葉を用いて書かれており何を言っているか全然わからなかったので、それらを分かろうとしたというのが動機であったと記憶している。受けた圏論の講義は数学科の講義であったから、圏論を純粋に数学的な理論として理解し始めたのは、最初に学ぼうと思ってからそれなりに時が経ってからの出来事であった。 -->

---

<!-- paginate: hold -->

<div style="margin: 0 auto;width: 80%;">
<img src="./materials/life_of_Kory_without_coloured_boxes.png" style="width: 100%; max-width: 100%" />
</div>

---

<div style="margin: 0 auto;width: 80%;">
<img src="./materials/life_of_Kory_full.png" style="width: 100%; max-width: 100%" />
</div>

---

<!-- paginate: true -->
<!-- header: 'この発表の位置付け' -->

<div id="amalgamating-uls-container">

- 10年間ほど（うち3年弱はフルタイムの仕事として）何らかのソフトウェアを作っている
* 一方、数学に向き合っていたのは（フルタイム換算で）3年ほど
* mathematician というよりは computer scientist だと思うし、
  computer scientist というよりは software engineer (*SWE-er*) の文脈に今は居る <!-- SPEAKER NOTE: 向き合った時間がすべてというわけでは当然無いが、しかし… -->
</div>

---

<!-- SPEAKER NOTE:
       この発表のアブストラクトには、このようなことを書きました。
       大体どういうことを書いたかというと、
        - 圏論は Computer Science には見るからにバリバリ応用されている
        - しかし、ソフトウェア技術者のコミュニティと CS のコミュニティの間にはそもそもそれなりの文化的障壁がある
        - 数理的な概念を学んでもらうには、コミュニティで共有されている「直観」をうまく活用できると良いかも、
          という話をしたい
       みたいなことを書いたわけです
-->

<div class="old-paper" style="margin: auto auto">
圏論は、型理論の圏論的意味論や関数型プログラミングの理論に応用が見出され、これら理論の記述に大きな影響を与えてきました。一方で、ソフトウェア技術者のコミュニティ（≠計算機科学者のコミュニティ）には、圏論に限らず数学理論全般が敬遠されがちであるという文化的障壁があり、それでもなお圏論を始めとする理論を学ぼうと果敢に挑戦する技術者は、この障壁に真っ向から向き合うことになります。本セッションでは、市井のソフトウェア技術者がどのようなところに強い直観を持ちがちであるか、という話をまず紹介し、その直観を利用して圏論的概念を学んでもらうためには、随伴概念をまず初めに教えるというのもあり得るのではないか、と、応用上の事情と教育的観点の二方向から論じてみます。
</div>

---

<!-- SPEAKER NOTE: つまり、教育の話をしたいというわけです。 -->

<div class="old-paper" style="margin: auto auto">
<span style="color: #bbb;">圏論は、型理論の圏論的意味論や関数型プログラミングの理論に応用が見出され、これら理論の記述に大きな影響を与えてきました。一方で、ソフトウェア技術者のコミュニティ（≠計算機科学者のコミュニティ）には、圏論に限らず数学理論全般が敬遠されがちであるという文化的障壁があり、それでもなお圏論を始めとする理論を学ぼうと果敢に挑戦する技術者は、この障壁に真っ向から向き合うことになります。本セッションでは、市井のソフトウェア技術者がどのようなところに強い直観を持ちがちであるか、という話をまず紹介し、その直観を利用して圏論的概念を学んでもらうためには、</span>随伴概念をまず初めに教えるというのもあり得るのではないか、と、応用上の事情と教育的観点の二方向から論じてみます。
</div>

<!-- SPEAKER NOTE:
       で、なんと、僕は圏論の専門家でなければ教育の専門家でもないため、どうしても
       speculation、憶測だとか、推測ですね、に基づく話をすることにはなります。
       しかしながら、圏論そのものにも、またある種の教育にもモチベーションはあって…
-->

---

<style scoped>
section {
  /* push text upwards */
  padding-bottom: 120px;
}
</style>

- 人々にはより良いソフトウェアを作ってもらいたいため、SWE-ingコミュニティに
  数学とCSの<u>*おいしい部分*</u>をお届けすることにそれなりに関心がある
  * <u>*おいしい部分*</u> = 「知的好奇心をくすぐられる」$\cap$「知ることが役に立つ」
  * freer monad（`FFree`）をエフェクトシステム＆計算概念の面から分解して
    説明する記事<span class="footnote">$^{[1]}$</span>を書いた（'25/12）
    <!-- SPEAKER NOTE: `FFree` は effectful program の higher-order abstract syntax による構文木で… -->
    - `FFree`は左Kan拡張<a href="https://hackage-content.haskell.org/package/kan-extensions-5.2.8/docs/Data-Functor-Kan-Lan.html"><code>Lan</code><span class="footnote">$^{[2]}$</span></a>の応用であるとも思える<span class="footnote">$^{([3],\text{§2.4})}$</span>のだが、記事では
    圏の話題は持ち出さず、一方自由代数の話を informal にするにとどめ、
    計算とプログラムの話をし続けた
    <!-- SPEAKER NOTE: 自由代数のアイデアというのはどうしても大事であるという確信があったから、informal にアイデアだけを伝えるというのを試みた。 -->
  * 「随伴の話からするといいかも」という提案はそのような文脈の上にある

<div style="position: absolute; bottom: 60px">
<span style="font-size: 13px">

<hr style="margin: 0">
<div style="margin-top: 10px">
<span class="footnote">[1]</span> R. Kondo, "作りながら考えるエフェクトシステム", <i>n月刊ラムダノート Vol.5, No.2(2025)</i>, pp. 43-111<br />
<span class="footnote">[2]</span> <a href="https://hackage-content.haskell.org/package/kan-extensions-5.2.8/docs/Data-Functor-Kan-Lan.html">https://hackage-content.haskell.org/package/kan-extensions-5.2.8/docs/Data-Functor-Kan-Lan.html</a><br />
<span class="footnote">[3]</span> O. Kiselyov, H. Ishii, "Freer monads, more extensible effects", <i>Haskell '15: Proceedings of the 2015 ACM SIGPLAN Symposium on Haskell</i>, pp. 94-105<br />
</div>

</span>
</div>

---

<!-- header: 'Speculative Claims' -->

<!-- SPEAKER NOTE: では、この発表でどういう話をしたいか、というところなのですが、先ほど speculation に基づく話をすることになるといった通り、二つの、教育効果に関する speculative な、つまり憶測に基づく claim を提示して、それについて話していくということをさせてください。それぞれについて後で補足を入れるので、まずは読み上げておくと、（読み上げる） -->

<style scoped>
blockquote {
  width: 100%;
}
</style>

<div id="amalgamating-uls-container">

- > <u>**Speculative Claim 1**</u>: SWE-er（特に関数型プログラマ）には、随伴の基本的な話
    （特に積-冪随伴）を圏、関手、自然変換の概念をきちんと定義する**よりも前に**
    説明することができて、これが*十分に enlighteningである*

* > <u>**Speculative Claim 2**</u>: *一般に*、一般論の帰結として出てくる面白い現象のうち
    ひとつ**だけ**を教えると、一般論を学んで嬉しくなれそうな人たちを**選択的に**引き寄せられる

* > <u>**Corollary (?) 3**</u>: SWE-er（特に関数型プログラマ）に随伴の話からすると、圏論一般を学んで嬉しくなることができそうな関数型プログラマを適切に motivate できる

</div>

---

<style scoped>
blockquote {
  width: 100%;
}
</style>

> <u>**Speculative Claim 1**</u>: SWE-er（特に関数型プログラマ）には、随伴の基本的な話
  （特に積-冪随伴）を圏、関手、自然変換の概念をきちんと定義する**よりも前に**
  説明することができて、これが*十分に enlighteningである*

<!-- SPEAKER NOTE:
        enlightening というのは、語義としては啓発的であるとか、
        目から鱗が落ちるような、とかそういう語なんですが…
-->

* *enlightening* ... 啓発的、目から鱗がおちるような
* SWE-ing の仕事の多くは、「アイデアを形式的に表現する」こと <!-- 型、プロトコル、契約… -->
  * 「語彙力」に対応して、設計や実装の選択肢が増える
* 積-冪随伴は、$\rightarrow\;$型という*見慣れた*型への見慣れない解釈を与えてくれる

<!-- SPEAKER NOTE:
        個人的な観測範囲での話ですが、プログラムを書く人のそれなりの割合の人が、
        型理論ではなくプログラミング言語の方の function type のことを、
        具体的な手続き処理を指すものの型であるという風に捉えているように思います。

        プログラムの文脈ではこの視点が正しい場面ももちろん存在しているわけですが、
        例えば、関数の集合論的な、グラフとしての解釈、つまり計算概念を内包しない「表」のような object としても
        関数は考えられ、その考え方がかなり色々なところ（W/M型、コモナド、コンテナ型などなど）で応用できるよ、という指摘をすると、
        それは確かに考えたことが無かった、という反応が返ってくることもあります。

        だから、enlightening とはいっても、全く新しい概念を提供するという話ではなく、
        ある意味で親しみ慣れたはずの function type の概念を別の視点から見せられるのではないか、
        という話をしてみたいわけです。これは、日常的に使っていた語彙の、文語的だったり、
        普段使っていた意味とは異なる意味を知るようなものに近いかもしれません。

        語彙が豊かになり表現がより鋭くなるというのは、十分に「役に立つ」
        という意味でも、enlightening であると言えるのではないかと思います。

        最後の点については後でもうちょっと詳しく話すので、次の Speculative Claim 2 を見ましょうか。
-->

---

<style scoped>
blockquote {
  width: 100%;
  max-width: 100%;
}
</style>

<!-- SPEAKER NOTE:
       さっきの Speculative Claim 1 は、SWE-ing の文脈というのを多分に含んでいたわけですが、
       こちらの主張はかなり一般的な話で、ソフトウェア工学も圏論も関係が無い話です。
-->

- > <u>**Speculative Claim 2**</u>: *一般に*、一般論の帰結として出てくる面白い現象のうち
    ひとつ**だけ**を教えると、一般論を学んで嬉しくなれそうな人たちを**選択的に**引き寄せられる
  - 選択的に ... 「面白そう！」と言ってくれる場合も「面白いけど別にいいかな」と
    言われてしまう場合もどちらもあるだろうが、それは別に良くて、
    学びたいかどうかの判断材料を一つ与えることができる

<!-- SPEAKER NOTE:
       これは例えば、「魔法のように動くアプリケーションがとてもシンプルに作れる」という結果だけを見せられて、
       「どうですか、このエコシステムに浸かってみませんか？」と勧誘するのに近い。
       それで「面白そう！」と言ってくれるか「うーん、面白いけど別にいいかな」と言われてしまうかは
       もちろん人によるが、少なくとも、学習者に、学びたいかどうかの判断材料を一つ与えることができる！
-->

---

<!-- header: 'Speculative Claims（再掲）' -->

<style scoped>
blockquote {
  width: 100%;
  max-width: 100%;
}
</style>

- > <u>**Speculative Claim 1**</u>: SWE-er（特に関数型プログラマ）には、随伴の基本的な話
    （特に積-冪随伴）を圏、関手、自然変換の概念をきちんと定義する**よりも前に**説明することができて、これが*十分に enlighteningである*

- > <u>**Speculative Claim 2**</u>: *一般に*、一般論の帰結として出てくる面白い現象のうち
    ひとつ**だけ**を教えると、一般論を学んで嬉しくなれそうな人たちを**選択的に**引き寄せられる

- > <u>**Corollary (?) 3**</u>: SWE-er（特に関数型プログラマ）に随伴の話からすると、圏論一般を学んで嬉しくなることができそうな関数型プログラマを適切に motivate できる

<!-- SPEAKER NOTE: ですから、これらの、実際に実験をしてみないと当然わかりませんが、僕の感覚としては妥当に聞こえる Claim を組み合わせれば、圏論を学んで嬉しくなれそうな SWE-er に学ぶ動機を適切に与えられるのではないか、と思って、そういう話を今日しにきたわけです。（スライドをめくる） -->

---

<style scoped>
li:nth-child(n+2) {
  opacity: 0.15
}
blockquote {
  width: 100%;
  max-width: 100%;
}
</style>

<!-- paginate: hold -->
<!-- header: 'Speculative Claims（再掲）' -->

- > <u>**Speculative Claim 1**</u>: SWE-er（特に関数型プログラマ）には、随伴の基本的な話
    （特に積-冪随伴）を圏、関手、自然変換の概念をきちんと定義する**よりも前に**説明することができて、これが*十分に enlighteningである*

- > <u>**Speculative Claim 2**</u>: *一般に*、一般論の帰結として出てくる面白い現象のうち
    ひとつ**だけ**を教えると、一般論を学んで嬉しくなれそうな人たちを**選択的に**引き寄せられる

- > <u>**Corollary (?) 3**</u>: SWE-er（特に関数型プログラマ）に随伴の話からすると、圏論一般を学んで嬉しくなることができそうな関数型プログラマを適切に motivate できる

<!-- SPEAKER NOTE: …というわけで、Categories に関係ない部分については説明したので、Categories に割と関係のある Speculative Claim 1 の話を今からしていきたいです。もしかしたら「積-冪随伴は説明されなくてもわかるよ！」という人も今のこの場には多いのかもしれませんが、ここはひとつ、仮に圏の話を何も知らない関数型プログラマ向けに話すとしたらどういう話をするか、ということについて話してみます。 -->

---

<style scoped>
section {
  /* push text upwards */
  padding-bottom: 120px;
}
</style>

<!-- paginate: true -->
<!-- header: '随伴関手対（普通の説明）' -->

<!-- SPEAKER NOTE: とはいっても、そもそも何が説明されようとしているのか、というのを共有しないと「どうしてこの説明がうまくいくのか」というのはつかめないでしょうから、まず、「普通の」、つまり圏論の教科書を開いたらだいたい書いてあるであろう説明をしてみます。 -->

随伴関手対の概念はいくつか同値な定義が考えられる

<div id="amalgamating-uls-container">

- triangle identityを満たす自然変換の組<span class="footnote">$^{(\text{[1]; 4.2.5})}$</span> <!-- ストリング図で書くと大変シンプルなのでこちらも好きなのですが… -->
* $\rm{Hom}$との合成の自然同型
  - 今日使うのはこっち
  * > <u>**定義 4<span class="footnote">$^{(\text{[1]; 4.1.1})}$</span>.**</u> $\mathcal{C}\;$と$\;\mathcal{D}\;$を<span style="color: #888; font-size: 17px">（局所小）</span>圏、$F: \mathcal{C} \rightarrow \mathcal{D}\;$と$\;G: \mathcal{D} \rightarrow \mathcal{C}\;$を関手とする。
  **随伴対**とは、三つ組$\;(F, G, \Phi)\;$であって、$\Phi\;$が（$c \in \rm{Ob}_\mathcal{C}\;$と$\;d \in \rm{Ob}_\mathcal{D}\;$について自然な）同型$\;\Phi_{\langle c, d \rangle}: \rm{Hom}_\mathcal{D}(F(c), d) \cong \rm{Hom}_\mathcal{C}(c, G(d))\;$を与えるものである。
  そのような$\;\Phi\;$が存在するとき、$F \dashv G$<span style="color: #666; font-size: 80%">（$F\;$は$\;G\;$の左随伴である）</span>という。

</div>

<div style="position: absolute; bottom: 60px">
<span style="font-size: 13px">

<hr style="margin: 0">
<span class="footnote">[1]</span> E. Riehl, "Category Theory in Context", <i>Dover Publications 2017</i>

</span>
</div>

---

<!-- header: '積-冪随伴（普通の説明）' -->

<style scoped>
section {
  /* push text upwards */
  padding-bottom: 120px;
}
</style>

- > <u>**定義 4<span class="footnote">$^{(\text{[1]; 4.1.1})}$</span>.**</u> $\mathcal{C}\;$と$\;\mathcal{D}\;$を<span style="color: #888; font-size: 17px">（局所小）</span>圏、$F: \mathcal{C} \rightarrow \mathcal{D}\;$と$\;G: \mathcal{D} \rightarrow \mathcal{C}\;$を関手とする。
  **随伴対**とは、三つ組$\;(F, G, \Phi)\;$であって、$\Phi\;$が（$c \in \rm{Ob}_\mathcal{C}\;$と$\;d \in \rm{Ob}_\mathcal{D}\;$について自然な）同型$\;\Phi_{\langle c, d \rangle}: \rm{Hom}_\mathcal{D}(F(c), d) \cong \rm{Hom}_\mathcal{C}(c, G(d))\;$を与えるものである。
  そのような$\;\Phi\;$が存在するとき、$F \dashv G$<span style="color: #666; font-size: 80%">（$F\;$は$\;G\;$の左随伴である）</span>という。

- > <span style="font-size: 95%"><u>**例 5<span class="footnote">$^{(\text{[2]; 9.7の系})}$</span>.**</u> $E\;$を集合とする。
    関手$\;(-) \times E: \mathbf{Set} \rightarrow \mathbf{Set}\;$を$\;(f: A \rightarrow B) \times E\;:=\;\left(\langle a, e \rangle^{\in A \times E} \mapsto \langle f(a), e \rangle^{\in B \times E}\right)$、
    関手$\;^E(-): \mathbf{Set} \rightarrow \mathbf{Set}\;$を$\;^E(f: A \rightarrow B) := \left(g^{\; \in\;^E{A}} \mapsto (f \circ g)^{\;\in\;^E{B}}\right)$
    で定めると、*カリー化*$\;\underline{\smash{\mathrm{curry}}}_{\langle A, B \rangle} : \mathrm{Hom}_\mathbf{Set}(A \times E, B) \cong \mathrm{Hom}_\mathbf{Set}(A,\;^E{B})\;$により
    随伴関係$\;(-) \times E \dashv\;^E(-)$ が成り立つ。これを<b>積-冪随伴</b>という。
    </span>

<div style="position: absolute; bottom: 40px">
<span style="font-size: 13px">

<hr style="margin: 0">
<span class="footnote">[1]</span> E. Riehl, "Category Theory in Context", <i>Dover Publications 2017</i>

<span class="footnote">[2]</span> S. Awodey, "Category Theory", <i>Oxford University Press 2010</i>

</span>
</div>

---

> <span style="font-size: 95%"><u>**例 5.**</u> $E\;$を集合とする。
  関手$\;(-) \times E: \mathbf{Set} \rightarrow \mathbf{Set}\;$を$\;(f: A \rightarrow B) \times E\;:=\;\left(\langle a, e \rangle^{\in A \times E} \mapsto \langle f(a), e \rangle^{\in B \times E}\right)$、
  関手$\;^E(-): \mathbf{Set} \rightarrow \mathbf{Set}\;$を$\;^E(f: A \rightarrow B) := \left(g^{\; \in\;^E{A}} \mapsto (f \circ g)^{\;\in\;^E{B}}\right)$
  で定めると、*カリー化*$\;\underline{\smash{\mathrm{curry}}}_{\langle A, B \rangle} : \mathrm{Hom}_\mathbf{Set}(A \times E, B) \cong \mathrm{Hom}_\mathbf{Set}(A,\;^E{B})\;$により
  随伴関係$\;(-) \times E \dashv\;^E(-)$ が成り立つ。これを<b>積-冪随伴</b>という。
  </span>
> > <span style="font-size: 95%"><u>**証明** <span style="font-size: 80%; color: #888">(自然性以外)</span>**.**</u>
    $\;\underline{\smash{\mathrm{curry}}}_{\langle A, B \rangle} : \mathrm{Hom}_\mathbf{Set}(A \times E, B) \cong \mathrm{Hom}_\mathbf{Set}(A,\;^E{B})\;$を、
    $\left(g^{\;\in\;^{A \times E}{B}}\right) \mapsto \left(\left(a^{\;\in A}\right) \mapsto \left(e^{\;\in E}\right) \mapsto g(\langle a, e \rangle)\right)^{\in\;^A(^E{B})}\;$で定めると、これの逆写像
    $\;\underline{\smash{\mathrm{uncurry}}}_{\langle A, B \rangle} : \mathrm{Hom}_\mathbf{Set}(A,\;^E{B}) \cong \mathrm{Hom}_\mathbf{Set}(A \times E, B)\;$を
    $\left(h^{\;\in\;^E{B}}\right) \mapsto \left(\left(\langle a, e \rangle^{\;\in A \times E}\right) \mapsto h(e)(a)\right)^{\in\;^{A \times E}{B}}\;$として取れる。
    </span>

* …というのが、よくある説明

<!-- SPEAKER NOTE: …なわけです。個人的には、この積-冪随伴を見て、「あぁ、同型が確かに自然にあるなぁ、随伴という関係性に確かにぴったりはまっているんだなぁ」、とだけ思うというのは、個人的には、結構勿体ないなと感じます。それでは、どう勿体ないと思っているのか、という話をするために、もし同じ話を関数型プログラマ向けにするとしたらどういうことを話すか、というところを次に話させてください。時間の都合上、「本当にプログラマに向けて話す」場合の…多分五倍速くらいで喋らないと話せないので、ある程度話をフィルタ・圧縮して話します。 -->

---

<!-- header: '関数型プログラマ向けの説明 ——&nbsp;`curry`-`uncurry`' -->

<style scoped>
section :is(marp-pre) {
  width: 100%;
}
section {
  /* push text upwards */
  padding-bottom: 150px;
}
</style>

<!--
変換器（これを直接スクリーンショットしている）: https://romannurik.github.io/SlidesCodeHighlighter/?theme=idx-light&font=Ubuntu+Mono&tab=2&size=25&sel=focus
Lean Web: https://live.lean-lang.org/#codez=CYUwZgBAxgrgTnAnhA3gQQgIQgYQL4QAUkAXERgOtYCUEAtAHy7VmEaNHYc7W0kC8AKAgQwMAHYQAhhH5NiEiACNZTSISkAaZb0GDQkCbATJ0WXAWIQy7eVyY8W5CFUy1u1oSLGSADlIBLOFUiABsQABciLR1PCH8ggG5RaR1hCCA
コード片：
def curry {A B C} (f : (A × B) -> C): (A -> (B -> C)) :=
  fun a => (fun b => f (a, b))

def uncurry {A B C} (f : A -> (B -> C)): (A × B) -> C :=
  fun pair => (let (a, b) := pair; f a b)
-->
<!-- we ought to amalgamate uls here but the lower one is hidden so forget it -->
- 先ほど出てきた$\;\underline{\smash{\mathrm{curry}}}\;$と$\;\underline{\smash{\mathrm{uncurry}}}\;$は、
  （パラメータ多相と関数型（function type）がある）プログラミング言語なら、![](./materials/lean4-curry-uncurry.png)のように、簡潔に書ける（[Lean Web Link](https://live.lean-lang.org/#codez=CYUwZgBAxgrgTnAnhA3gQQgIQgYQL4QAUkAXERgOtYCUEAtAHy7VmEaNHYc7W0kC8AKAgQwMAHYQAhhH5NiEiACNZTSISkAaZb0GDQkCbATJ0WXAWIQy7eVyY8W5CFUy1u1oSLGSADlIBLOFUiABsQABciLR1PCH8ggG5RaR1hCCA)）<span style="font-size: 80%; color: #888">（次ページに解説アリ）</span>

<div style="opacity: 0.15">

- 言語・エコシステムにもよるが、これらの関数（と実質的に等価<span class="footnote">$^{[1]}$</span>な操作）は空気のように使う
- したがって、関数型プログラマにとっても、curry/uncurryの存在は比較的受け入れられそう
</div>

<div style="position: absolute; bottom: 30px; opacity: 0.15">
<span style="font-size: 13px">

<hr style="margin: 0">
<span class="footnote">[1]</span> 例えば、発表者の手に一番馴染んでいる Scala という言語だと、<a href="https://www.scala-lang.org/api/current/scala/Function2.html"><code>Function2</code></a>という「二変数関数の型」が特別に用意されており、タプルを取る<a href="https://www.scala-lang.org/api/current/scala/Function1.html"><code>Function1</code></a>よりこちらを使うことが多い。
<!-- we manually close the gap of <p>: -->
<p style="margin-top: -5px">カリー化された<a href="https://www.scala-lang.org/api/current/scala/Function1.html"><code>Function1</code></a>を<a href="https://www.scala-lang.org/api/current/scala/Function2.html"><code>Function2</code></a>に変換するのはランタイムに起こることまで考えれば厳密には uncurrying とは異なるが、
その点を除けば同一視して差し支えないはずである。<br>
また、Scalaでは<a href="https://stackoverflow.com/a/7287481">parameter clauseを複数書けたり</a>、<a href="https://docs.scala-lang.org/scala3/book/fun-eta-expansion.html">eta expansion</a>という機能が存在したりしており、これまた厳密にはcurryingとは違うが、<br>
これらを使っていると「頭の中でcurry化する」ことが自然に求められる。</p>
</span>
</div>


---

<img src="./materials/lean4-curry-local-environment.png" style="width: 100%; max-width: 100%" />
<div style="margin: 0 auto">

`curry`を実装している最中の型環境（*typing environment*）
</div>

<!-- SPEAKER NOTE:
    - 「コードを書こうとしている位置でどんな変数が使えるか」という情報を (local) (typing) environment という。
      Lean 4 だと InfoView という（画像右側の）タブに、カーソル位置での environment を表示できる。
    - 引数として変数を受け取ると、その変数は local environment に追加される。
    - ところで、関数型 `A => B => C` の値を実装するときには、
      `a: A` を引数に取って、その後 `b: B` を引数に取って最終的に `C` を返す関数を書くので、
      local environment に `a: A` と `b: B` がある状態で `C` を返すコードを書くことになる。
      これには `f: (A, B) => C` という形で関数があれば十分である、というのが curry で起こっていることである。
    - 命題論理での証明と同じ（カリー・ハワード対応）
    - 一方、`pair: (A, B)` を引数に一度取ったら、これを分解して `a: A` と `b: B` を local environment に追加できる。
      これにより、`f: (A, B) => C` という形の関数を使うことができる、というのが uncurry で起こっていることである。
-->

---

<img src="./materials/lean4-uncurry-local-environment.png" style="width: 100%; max-width: 100%" />
<div style="margin: 0 auto">

`uncurry`を実装している最中の型環境（*typing environment*）
</div>

<!-- SPEAKER NOTE:
    - 一方、`pair: (A, B)` を引数に一度取ったら、これを分解して `a: A` と `b: B` を local environment に追加できる。
      これにより、`f: (A, B) => C` という形の関数を使うことができる、というのが uncurry で起こっていることである。
-->

---

<style scoped>
section :is(marp-pre) {
  width: 100%;
}
section {
  /* push text upwards */
  padding-bottom: 170px;
}
</style>

<div id="amalgamating-uls-container">

- 先ほど出てきた$\;\underline{\smash{\mathrm{curry}}}\;$と$\;\underline{\smash{\mathrm{uncurry}}}\;$は、
  （パラメータ多相と関数型（function type）がある）プログラミング言語なら、![](./materials/lean4-curry-uncurry.png)のように、簡潔に書ける（[Lean Web Link](https://live.lean-lang.org/#codez=CYUwZgBAxgrgTnAnhA3gQQgIQgYQL4QAUkAXERgOtYCUEAtAHy7VmEaNHYc7W0kC8AKAgQwMAHYQAhhH5NiEiACNZTSISkAaZb0GDQkCbATJ0WXAWIQy7eVyY8W5CFUy1u1oSLGSADlIBLOFUiABsQABciLR1PCH8ggG5RaR1hCCA)）
* 言語・エコシステムにもよるが、これらの関数（と実質的に等価<span class="footnote">$^{[1]}$</span>な操作）は空気のように使う
* したがって、関数型プログラマにとっても、curry/uncurryの存在は比較的受け入れられそう

</div>

<!-- SPEAKER NOTE:
       …というわけで、積と冪が随伴関係にあること自体は、（自然性を強調しなければ（Theorems for Free があるので、もちろん言語の体系によるが、実際 technical にも後回しをしてよい））十分に説得しうると思います。
       これは数倍速で話しているので、プログラマ向けでも、足並みを揃えるにはもう少し遅く話す必要はあるんですが、説明は可能だと思います。
       
       問題は、積と冪が随伴関係にあることを確認したあと、その随伴関係がどのようなことを言っているかというのを解釈する部分です。
       先ほど「随伴という関係性に確かにぴったりはまっているんだなぁ、とだけ思うというのは、個人的には、結構勿体ないなと感じます」と言った部分ですね。
       そこについて話します。
-->

<div style="position: absolute; bottom: 30px">
<span style="font-size: 13px">

<hr style="margin: 0">
<span class="footnote">[1]</span> 例えば、発表者の手に一番馴染んでいる Scala という言語だと、<a href="https://www.scala-lang.org/api/current/scala/Function2.html"><code>Function2</code></a>という「二変数関数の型」が特別に用意されており、タプルを取る<a href="https://www.scala-lang.org/api/current/scala/Function1.html"><code>Function1</code></a>よりこちらを使うことが多い。
<!-- we manually close the gap of <p>: -->
<p style="margin-top: -5px">カリー化された<a href="https://www.scala-lang.org/api/current/scala/Function1.html"><code>Function1</code></a>を<a href="https://www.scala-lang.org/api/current/scala/Function2.html"><code>Function2</code></a>に変換するのはランタイムに起こることまで考えれば厳密には uncurrying とは異なるが、
その点を除けば同一視して差し支えないはずである。<br>
また、Scalaでは<a href="https://stackoverflow.com/a/7287481">parameter clauseを複数書けたり</a>、<a href="https://docs.scala-lang.org/scala3/book/fun-eta-expansion.html">eta expansion</a>という機能が存在したりしており、これまた厳密にはcurryingとは違うが、<br>
これらを使っていると「頭の中でcurry化する」ことが自然に求められる。</p>
</span>
</div>

---

<style scoped>
blockquote {
  width: 100%;
  max-width: 100%;
}
</style>

<!-- header: '関数型プログラマ向けの説明 ——「実装難易度」' -->

<!-- SPEAKER NOTE:
       プログラムと論理というのは、Curry-Howard 同型対応をはじめとして強い結びつきがありますから、
       この最初の文はそのままでは本当に何も言っていないんですが、型 A → B の関数を実装するというのを
       A に対応する命題を仮定して B に対応する命題を証明する、ということに読み替えることができて、
       これはつまり A → B という含意を証明する、と読めて、この証明の難易度、みたいなものを考えることができると思います。

       という話はもちろん、プログラムと論理を同一視している計算機科学寄りの人向けの話になってしまうわけですが、
       一方、僕が思うに、ソフトウェア工学者というのはこの「証明難易度」のことを「実装難易度」、あるいは
       「実装可能性」だと認識しているのだと考えています。

       というわけで、議論の途中に公理を追加するという大変乱暴なことを今からしてしまいますが、
       こういうことも言えるんじゃないかと思います。つまり…（Speculative Claim 4 を読む）
-->

- $\rm{Hom}(A, B)\;$の値を一つ与えることは、型$\;A \rightarrow B\;$の関数を一つ実装することに対応する

* > <u>**Speculative Claim 4**</u>: 経験を積んだ SWE-er（関数型プログラマに限らず）は、
    *propositions as types* のパラダイムや Curry-Howard 同型対応などの
    具体的な主張を知らなくても、「結果型の値を構築する難易度に対して、引数が持つ
    情報の豊かさが十分であるか」という情報量比較の感覚が養われている

  - 「コードを書いた量」というよりは、インターフェースに対する実装を書いた経験や、
  逆に自らインターフェースを設計した経験から得られる感覚

<!-- SPEAKER NOTE:
        物を大人数で作るとき、それぞれの実装者が他の人の担当部分のことを
        一切考慮しないという態度を取ってしまうと、全体としてうまく繋がらなくなってしまう。

        そういったことを避けるために、ソフトウェアを設計するときには
        プロトコルやインターフェースを定義して、各実装者の責任範囲を
        お互いに把握する、ということが行われるわけなのですが、
        この時、お互いに渡す情報や連携が足りなかったりすると
        そもそも実装が不可能になったりするんですね。

        逆に、必要以上に情報を渡しすぎると、性能が悪化したり、
        そもそも実装が煩雑になったりするわけで、どちらも避けようと、
        インターフェース部分を何度も作り直す、というのは、
        工学者にとっては日常茶飯事になっていますし、本当に至る所、
        至るレイヤーで発生している構造なわけです。

        そのような「調整行為」を通じて、ソフトウェア工学者は設計能力が上がっていくのだと思いますから、
        このスライドで言っているような Speculation は妥当だと思っているわけですね。

        話が長くなりましたが、そういう、「関数の実装難易度」というレンズを通して積-冪随伴を
        見てみる、という語り口は、SWE-er にはよく通じるのではないか、と思うわけです。
-->

---

<!-- header: '関数型プログラマ向けの説明 ——「実装難易度」を通して見る（$積_E \dashv 冪_E$）' -->

- 積-冪随伴の同型というのは、$\rm{Hom}(A \times E, B) \cong \rm{Hom}(A, ^E{B})\;$であった
* $\rm{Hom}$間の同型対応というのは、その型の値を構築する難易度が（厳密に）同等である、と
  主張していると言っても良い
  - 「引数側に$\;E\;$を新たに置くと（$e: E\;$の情報を$\;B\;$を作るのに使えるから）実装が簡単になる一方、結果型に$\;E \rightarrow\;$を付けると（結果型への要求が緩和されるから）*ちょうど同じ分だけ*実装が簡単になる」と自然同型が述べていると読める。

---

<style scoped>
section {
  /* push text upwards */
  padding-bottom: 170px;
}
</style>

- 直感的には、$A \rightarrow B\;$というのは、$B$の値の構築を完了しきるために必要な情報を$A$がすべて運んできている、ということだと思える
* 引数側に$\;E\;$を置く（$\;E\;$ぶんの情報を新たに追加する）のと同じくらい含意を
  簡単にするには、結果型の厳密さへの要求を緩和する必要がある。
* つまり、$E \rightarrow (-)$という操作は、$E$の分だけ情報が欠落することを
  許容するような操作である、と読める
  - 別の（とても簡単な）随伴関係<span class="footnote">$^{[1]}$</span>であるところの $(x + y) \geq_\mathbb{Z} z  \Longleftrightarrow x \geq_\mathbb{Z} (z - y)$
    と似た<span class="footnote">$^{[2]}$</span>現象が（ただの半順序より複雑な圏の中で）起こっている、と読むことができる。

<!-- 整数値が「モノの情報量」を、≥ が「情報量が十分である」をモデルしていると、そのように読んでみて欲しい。 -->

<div style="position: absolute; bottom: 40px">
<span style="font-size: 13px">

<hr style="margin: 0">
<span class="footnote">[1]</span> 見慣れた対象であろうからと$\mathbb{Z}$を書いたが、任意の順序群で同じことが起こる

<span class="footnote">[2]</span> 「似た」とあるが、これと積-冪随伴の違いこそ、随伴と圏同値を隔てるものである（順序群の話は圏同値どころか圏同型を定めている）。<br>そのような意味で、圏同値は緩い圏同型であり、随伴は緩い圏同値になっている。「どこ」が緩くなっているのかというのに着目すると違いが分かりやすい。

</span>
</div>

---

<!-- header: 'まとめ' -->

- $(-) \times E\;\;\ldots\;$「情報を添加する」操作、
  $E \rightarrow (-)\;\ldots\;$「情報を削減する<span style="font-size: 80%; color: #888">（したものを許す）</span>」操作
- これは、プログラマにはあまり馴染みのない、しかし
  *enlightening*（<u>**Speculative Claim 1**</u>）かつ
  理解可能（<u>**Speculative Claim 4**</u>）な視点ではなかろうか
- 「なにがこの直観を支持するのか？」というところに興味を引けるなら、
  抽象論への適切な誘いになるのではないか

<!-- …というのが、今回ここに持ってきたかった話でした。ご清聴くださりありがとうございます。 -->

---

<!-- header: 'Bibliography' -->

<div style="font-size: 80%">

- R. Kondo, "作りながら考えるエフェクトシステム", <i>n月刊ラムダノート Vol.5, No.2(2025)</i>, pp. 43-111
- O. Kiselyov, H. Ishii, "Freer monads, more extensible effects", <i>Haskell '15: Proceedings of the 2015 ACM SIGPLAN Symposium on Haskell</i>, pp. 94-105
- E. Riehl, "Category Theory in Context", <i>Dover Publications 2017</i>
- S. Awodey, "Category Theory", <i>Oxford University Press 2010</i>

</div>

<!-- header: '想定質問 A: 関数型をこのように捉えてモデリングを行うことはある？'

common ではないと思うが、以前関わったプロジェクトで、「ObjId が欠けたオブジェクト」を `ObjId -o Obj` とモデリングしたことはある。オブジェクトの型 `O1, O2, O3, ...` が大量にあり、それぞれに「Id が欠けた部分」を定義すると定義するシンボルが二倍になり、それでもいい場面はあるかもしれないが、そうしないほうが良いという判断をしたことがある。

また、Reader e a を「`a`」として見られるようになるという話もある

---

<!-- header: '想定質問 B: 「情報を削減する」という見方のモデリング以外の応用は？'

- Specification by adjointness
  - 「テンソル積である」ことの普遍性/随伴による定義
  - $\partial$ for datatypes（めっちゃ面白いので読んで～）
    - One interesting application of this idea I know concerns *datatype derivatives* (Abbot, Altenkirch, Ghani, McBride, 2005; http://www.cs.nott.ac.uk/~txa/publ/jpartial.pdf) , which is a "container-like structure that has exactly one data field missing" (an abstraction of *tree zipper* (Huet, 1997)). The derivative of a container is specified as a right adjoint to product of a container in the category of linear transformations of containers (no data-field duplication or discarding), which is exactly the extension of the idea I showed today.

---

<!-- header: '想定質問 C: なぜモナドの話をしないのか？'

Monads are very useful in either (1) giving a semantics of effectful computations (*computer scientists' view*) (2) *describing* effectful computations (*programmers' view*), and AFAIC, do not act as a good invitation to the theoretical side of functional programming. If one is interested in the question *what is a computation*, monads are excellent as an introductory topic. But if one is interested in *what perspective does this model give when programming*, monads probably don't answer that question well enough, at least not as immediately as adjoints did.

---

<!-- header: '想定質問 D: 自然性の話はしないでよかったのか？'

（Wadler の結果について　internal parametricity がめっちゃ気になるというのも言及してよいかも）

---

<!-- header: '想定質問 E:「左随伴が情報を添加し右随伴がそのぶん消す」は一般に有効な直観？'

少なくとも、monadic adjunction についてはそう
monadic でない adjunction もいくつか確かめてみたが、
例えば、Disc ⊣ Forget ⊣ Indisc : Set → Top とか colim ⊣ const ⊣ lim もそう
Galois 接続もかなりそう
