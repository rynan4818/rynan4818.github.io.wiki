- [冴えないModの作り方 ～Beat Saber～](https://note.com/denpadokei/n/n65de5120b5d5)

    デンパ時計さんのmodの作り方note記事。2022年の記事ですが環境構築は今も変わりません。

- [BeatSaberModdingTools](https://github.com/Zingabopp/BeatSaberModdingTools)

    上の記事でインストール説明がありますが、BeatSaber用のModを作るためのVisualStudio用のツールです。modのcsprojではBeatSaberのインストールパスとして`BeatSaberDir`を設定するようになっていますが、そのパスを設定するための*.csproj.userを自動的に作成できる機能があります。（最近はうまく動作しないこともある？) 他にBeatSaber用の参照アセンブリ(DLL)を追加するメニュー（これが一番良く使う）が追加されます。このツールですがBSManagerがインストールされていない環境ではエラーになるようです。デンパ時計さんが[修正版](https://github.com/denpadokei/BeatSaberModdingTools/releases)をリリースしています。

- [UnityModdingTools.Templates.BeatSaber](https://marketplace.visualstudio.com/items?itemName=Zingabopp.BeatSaberModTemplates)

    これも記事内で説明がありますが、modを作るためのVisualStudioのテンプレートです。コメントの日本語化＋Zenject用追加テンプレートの[BSIPA-PluginTemplates](https://github.com/rynan4818/BSIPA-PluginTemplates)を私の方でも公開していますので、こちらも参考にどうぞ。

- [dnSpy](https://github.com/dnSpy/dnSpy)

    記事内で解説されていますが、BeatSaber本体のアセンブリを逆コンパイルするツールです。modはゲーム本体の機能を触ることが大半なので必須ツールになります。dnSpyの使い方ですが、ネットで検索すると対象のDLLやEXEを書き換える記事が多いですが、mod製作でやりたいことは解析です。基本的にSearchとAnalyzeを使うのですが、[ソースコード解析](https://w.atwiki.jp/bannerlord/pages/85.html)が一番わかりやすいです。

- [Harmony2](https://harmony.pardeike.net/)

    BeatSaber本体や他のプラグインの挙動を変更したい場合のパッチツールです。BSIPAと一緒にインストールされます。実際にはHarmony2のフォーク版の[HarmonyX](https://github.com/BepInEx/HarmonyX)がインストールされます。基本的な使い方はHarmony2のマニュアルを見てください。

    他のゲームの記事ですが、Harmonyの使い方の参考になります。BeatSaberでmod製作に関する日本語のこういう記事は無いので、他のUnityゲーム向けのmod記事も参考にします。

    - [Harmonyフレームワークの使い方](https://github.com/pasaran66088459/how_to_create_oni_mods_japanese/blob/master/harmony_flamework_guide.md)
    - [Harmony(MOD)メモ](https://seesaawiki.jp/mod_memo/d/Harmony%28MOD%29%A5%E1%A5%E2)

- [BepInEx.AssemblyPublicizer.MSBuild](https://www.nuget.org/packages/BepInEx.AssemblyPublicizer.MSBuild)

    BeatSaber本体や他のmodのDLLを参照アセンブリに加える際に、privateやinternalなどのアクセス制限をpublic化してくれるライブラリ。
    VisualStudioのNuGetでインストールして、csprojのpublic化したいアセンブリに`<Publicize>True</Publicize>`を追加するとpublic化されます。
    ちなみに、2024/10/21現在Ver0.4.2だと動作しないので、一つ前の0.4.1を使用してください。

- [SiraUtil-Docs](https://github.com/ProjectSIRA/SiraUtil-Docs/tree/main/docs)

    [SiraUtil](https://github.com/Auros/SiraUtil)の使い方のマニュアル。古い記事なので変わってる部分もあるので注意です。BeatSaberはZenjectを使っているので、mod製作でもZenjectを使ったほうが都合が良いことが多いです。でもZenjectはよくわからずに使うと問題があるので、多少なりとも勉強が必要です。Zenjectを使わなくもmodは作れますが、オープンソースになっているBeatSaberのmodの大半がZenjectを使っているので、ならったほうが色々楽です。

- [RuntimeUnityEditor](https://github.com/Caeden117/RuntimeUnityEditor)

    BeatSaberの起動中にUnityEditorの様にゲームオブジェクトのインスペクターの内容を表示できます。[BSMGでビルドしたものが貼られています](https://discord.com/channels/441805394323439646/443146108420620318/870865024908927018)

- [ChroMapperプラグインの創りかた](https://note.com/rynan/n/nb1aa807bea9d)

    BeatSaberのマッピングツールのChroMapperプラグインの作り方ですが、BeatSaberと同じUnityのためmodと殆ど同じ理屈で作っています。Unityのことよく分かって無い人がmod製作をしてみたいときに、特に参考になると思います。

BeatSaberのmod製作はC#、Unity、mod特有のライブラリやツールの知識が必要で敷居が高いです。C#の経験はなくても構いませんが（私自身mod作りでC#を学びました）他のプログラミング言語経験は結構必要です。少なくても何個かプログラムを作ってそれなりに経験を積んでないと難しいと思います。BeatSaberのmod製作の参考記事は殆どありません。(なるるるるなさんのpixivFANBOXの昔の記事にいくつかあるので、支援されている方は参考にしても良いと思います）

mod製作の手がかりは他のmodのソースコードになるので、作りたい機能に似たものを他のmodのソースを参考にすることが多々あります。私のmodも全てOSSにしているのは、私もそうやって他を参考したので、他の人の参考なればと思ってそうしています。

あとは、Unityの知識は必要です。できれば簡単なUnityのゲームを本や記事を見ながらでも良いので作ってみて、Unityの基礎を学んだほうが良いです。作譜経験がある方は、ChroMapperのプラグインとか作ってみるのも良いです。BeatSaberと違ってdnSpyで解析は不要で、まずChroMapperのソースを改造してみて、それをプラグインで外から同じようなことをさせればよいだけです。ほぼ同じ理屈でBeatSaberのmodも作れるので理解が深まります。

デンパ時計さんの記事でも書かれていますが、mod製作は気合が必要です(たぶん一番重要）、頑張ってください。