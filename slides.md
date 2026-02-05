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
</style>

<!-- _class: title -->
<!-- paginate: false -->

# 私見：関数型プログラマには、自然変換より前に<br />&nbsp;&nbsp;随伴について話すべきではなかろうか

## Ryosuke Kondo ([@Kory__3](https://twitter.com/Kory__3))

> Categories in Tokyo 第2回集会 
> 2026/02/07 （一日目）

<!-- SPEAKER NOTE:
        普段の発表では、別に自分の identity を出す必要が無いと思っているので自己紹介をしないがちなんですが、
        今回の発表は、発表者がどういう人なのかにそれなりに依存すると思うので、自己紹介から始めます。
-->

---

<!-- paginate: true -->
<!-- header: '自己紹介' -->
<!-- footer: '**Categories in Tokyo #2**' -->

（TODO: @hsjoihs に外注した図を貼る その１）

<!-- SPEAKER NOTE: 元々、圏論を学ぼうと思ったのは数学科の講義を受けるよりも一、二年ほど前のはずで、エフェクト付き計算の表示的意味論について学ぼうとしたときに、参考にしようとした文献がことごとく圏の言葉を用いて書かれており何を言っているか全然わからなかったので、それらを分かろうとしたというのが動機であったと記憶している。受けた圏論の講義は数学科の講義であったから、圏論を純粋に数学的な理論として理解し始めたのは、最初に学ぼうと思ってからそれなりに時が経ってからの出来事であった。 -->

---

（TODO: @hsjoihs に外注した図を貼る その２）

---

<!-- header: 'この発表の位置付け' -->

- 10年間ほど（うち3年弱はフルタイムの仕事として）何らかのソフトウェアを作っている
* 一方、数学に向き合っていたのは（フルタイム換算で）3年ほど
* mathematician というよりは computer scientist だと思うし、
  computer scientist というよりは software engineer (*SWE*) の文脈に居るはず <!-- SPEAKER NOTE: 向き合った時間がすべてというわけでは当然無いが、しかし… -->

---

TODO: 発表アブストを quote して、「教育的観点」の話をしたいということを示す（で、なんと、僕は教育の専門家ではないため、かなり speculation が入るということを断りたい…教育の専門家ではない**が、しかし、**ある種の教育というのは結構モチベーションがあるというのを次のスライドで言いたい）

---

<style scoped>
section {
  /* push text upwards */
  padding-bottom: 120px;
}
</style>

- 人々にはより良いソフトウェアを作ってもらいたいため、SWE-ingコミュニティに
  数学/CSの<u>*おいしい*</u>*部分*をお届けすることにそれなりに関心がある
  * <u>*おいしい*</u> = 「知的好奇心をくすぐられる」$\cap$「知ることが役に立つ」
  * freer monad（`FFree`）を計算概念の面から説明する記事<span class="footnote">$^{[1]}$</span>を書いた（'25/12）
    <!-- `FFree` は effectful program の higher-order abstract syntax による構文木で… -->
    - 圏論的には`FFree`は左Kan拡張の応用であるとも思える<span class="footnote">$^{[2]}$</span>のだが、記事では圏の話題は全くといっていいほど持ち出さず、自由代数の話をちょろっと informal にするにとどめ、計算とプログラムの話をし続けた
      <!-- SPEAKER NOTE: 「知っている人」にはある種の左Kan拡張として説明するとすぐに説明が終わるかもしれないが、想定していた target audience ではかえって理解が難しくなるであろう -->
  * 「随伴の話からするといいかも」という提案はそのような文脈の上にある

<div style="position: absolute; bottom: 40px">
<span style="font-size: 13px">

<hr style="margin: 0">
<span class="footnote">[1]</span> R. Kondo, "作りながら考えるエフェクトシステム", <i>n月刊ラムダノート Vol.5, No.2(2025)</i>, pp. 43-111

<span class="footnote">[2]</span> O. Kiselyov, H. Ishii, "Freer monads, more extensible effects", <i>Haskell '15: Proceedings of the 2015 ACM SIGPLAN Symposium on Haskell</i>, pp. 94-105

</span>
</div>

---

<!-- header: 'Speculative Claims' -->

<!-- SPEAKER NOTE: では、この発表でどういう話をしたいか、というところなのですが、二つの、教育に関する speculative な、つまり推測に基づく claim を提示して、それについて話していくということをさせてください。それぞれについて後で補足を入れるので、まずは読み上げておくと、（読み上げる） -->

- > <u>**Speculative Claim 1**</u>: SWE（特に関数型プログラマ）には、随伴の基本的な話（特に積-冪随伴）を圏、関手、自然変換の概念をきちんと定義する**よりも前に**説明することができて、これが*十分に enlighteningである*

* > <u>**Speculative Claim 2**</u>: *一般に*、一般論の帰結として出てくる面白い現象のうちひとつ**だけ**を教えると、一般論を学んで嬉しくなりそうな人たちを**適切に釣れ**る

* > <u>**Corollary (?) 3**</u>: SWE（特に関数型プログラマ）に随伴の話からすると、圏論一般を学んで嬉しくなることができそうな関数型プログラマを適切に motivate できる

---

> <u>**Speculative Claim 1**</u>: SWE（特に関数型プログラマ）には、随伴の基本的な話（特に積-冪随伴）を圏、関手、自然変換の概念をきちんと定義する**よりも前に**説明することができて、これが*十分に enlighteningである*

（TODO: Speculative Claim 1 について補足説明を入れる。*enlightening*の話もしたい）

<!-- SPEAKER NOTE: enlightening と言っているのは、「目から鱗」という意味であり、function typeに対する新しい視点を提供してくれる、という話をしたい。 -->

---

* > <u>**Speculative Claim 2**</u>: *一般に*、一般論の帰結として出てくる面白い現象のうちひとつ**だけ**を教えると、一般論を学んで嬉しくなりそうな人たちを**適切に釣れ**る

（TODO: Speculative Claim 2 について補足説明を入れる）

<!-- SPEAKER NOTE: これは例えば、「魔法のように動くアプリケーションがとてもシンプルに作れる」という結果だけを見せられて、「どうですか、このエコシステムに浸かってみませんか？」と勧誘するのに近い。それで「面白そう！」と言ってくれるか「うーん、面白いけど別にいいかな」と言われてしまうかはもちろん人によるが、少なくとも、学習者に、学ぶかどうかの判断材料を一つ与えることができる！ -->

---

<!-- header: 'Speculative Claims（再掲）' -->

- > <u>**Speculative Claim 1**</u>: SWE（特に関数型プログラマ）には、随伴の基本的な話（特に積-冪随伴）を圏、関手、自然変換の概念をきちんと定義する**よりも前に**説明することができて、これが*十分に enlighteningである*

- > <u>**Speculative Claim 2**</u>: *一般に*、一般論の帰結として出てくる面白い現象のうちひとつ**だけ**を教えると、一般論を学んで嬉しくなりそうな人たちを**適切に釣れ**る

- > <u>**Corollary (?) 3**</u>: SWE（特に関数型プログラマ）に随伴の話からすると、圏論一般を学んで嬉しくなることができそうな関数型プログラマを適切に motivate できる

(TODO: Speculative Claim 2 と Corollary (?) 3 を inactive (opacity 0.15) にしたスライドを一枚挟むと transition がしやすい )

<!-- SPEAKER NOTE: ですから、これらの、実際に実験をしてみないと当然わかりませんが、僕の感覚としては妥当に聞こえる Claim を組み合わせれば、圏論を学んで嬉しくなれそうな人に学ぶ動機を適切に与えられるのではないか、と思って、そういう話を今日しにきたわけです。…というわけで、Categories に関係ない部分については説明したので、Categories に割と関係のある Speculative Claim 1 の話を今からしていきたいです。もしかしたら「積-冪随伴は説明されなくてもわかるよ！」という人も今のこの場には多いのかもしれませんが、ここはひとつ、仮に圏の話を何も知らない関数型プログラマ向けに話すとしたらどういう話をするか、ということについて話してみます。 -->

---

<style scoped>
section {
  /* push text upwards */
  padding-bottom: 120px;
}
</style>

<!-- header: '随伴関手対（普通の説明）' -->

<!-- SPEAKER NOTE: とはいっても、そもそも何が説明されようとしているのか、というのを共有しないと「どうしてこの説明がうまくいくのか」というのはつかめないでしょうから、まず、「普通の」、つまり圏論の教科書を開いたらだいたい書いてあるであろう説明をしてみます。 -->

随伴関手対の概念はいくつか同値な定義が考えられる。
- triangle identityを満たす自然変換の組$^{(\text{[1]; 4.2.5})}$ <!-- ストリング図で書くと大変シンプルなのでこちらも好きなのですが… -->
* $\rm{Hom}$との合成の自然同型
  - 今日使うのはこっち
  * > <u>**定義 4<span class="footnote">$^{(\text{[1]; 4.1.1})}$</span>.**</u> $\mathcal{C}\;$と$\;\mathcal{D}\;$を<span style="color: #888; font-size: 17px">（局所小）</span>圏、$F: \mathcal{C} \rightarrow \mathcal{D}\;$と$\;G: \mathcal{D} \rightarrow \mathcal{C}\;$を関手とする。
  **随伴対**とは、三つ組$\;(F, G, \Phi)\;$であって、$\Phi\;$が（$c \in \rm{Ob}_\mathcal{C}\;$と$\;d \in \rm{Ob}_\mathcal{D}\;$について自然な）同型$\;\Phi_{\langle c, d \rangle}: \rm{Hom}_\mathcal{D}(F(c), d) \cong \rm{Hom}_\mathcal{C}(c, G(d))\;$を与えるものである。そのような$\;\Phi\;$が存在するとき、$F \dashv G$（$F\;$は$\;G\;$の左随伴である）という。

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

<!-- header: '積-冪随伴（普通の説明）' -->

<!-- SPEAKER NOTE: とはいっても、そもそも何が説明されようとしているのか、というのを共有しないと「どうしてこの説明がうまくいくのか」というのはつかめないでしょうから、まず、「普通の」、つまり圏論の教科書を開いたらだいたい書いてあるであろう説明をしてみます。 -->

- > <u>**定義 4<span class="footnote">$^{(\text{[1]; 4.1.1})}$</span>.**</u> $\mathcal{C}\;$と$\;\mathcal{D}\;$を<span style="color: #888; font-size: 17px">（局所小）</span>圏、$F: \mathcal{C} \rightarrow \mathcal{D}\;$と$\;G: \mathcal{D} \rightarrow \mathcal{C}\;$を関手とする。
  **随伴対**とは、三つ組$\;(F, G, \Phi)\;$であって、$\Phi\;$が（$c \in \rm{Ob}_\mathcal{C}\;$と$\;d \in \rm{Ob}_\mathcal{D}\;$について自然な）同型$\;\Phi_{\langle c, d \rangle}: \rm{Hom}_\mathcal{D}(F(c), d) \cong \rm{Hom}_\mathcal{C}(c, G(d))\;$を与えるものである。そのような$\;\Phi\;$が存在するとき、$F \dashv G$（$F\;$は$\;G\;$の左随伴である）という。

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
