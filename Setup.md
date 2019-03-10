[Releases](https://github.com/stratosphere2018/congame.lib/releases)から好きなバージョンのパッケージを選び、ダウンロードします。

メニューのツールから[NuGet パッケージ マネージャ(N)]→[パッケージ マネージャ 設定(P)]を選びます。

![設定画面](https://github.com/stratosphere2018/congame.lib/raw/v1.1/Img/nuget%20setup.png)

上記画像の[ソース(S)]の欄に先ほどダウンロードしたパッケージが保存してある場所を指定します。(今後増える可能性を考えて、特定のフォルダを作ることをお勧めします。)

設定が完了したら[OK]をクリックして設定画面を閉じ、再びメニューのツールから今度は[NuGet パッケージ マネージャ(N)]→[ソリューションのNuGetパッケージの管理(N)...]を選ぶか、ソリューションエクスプローラーのソリューションかプロジェクトを右クリックして出てくるメニューの同様の項目を選びます。

![インストール画面](https://github.com/stratosphere2018/congame.lib/raw/v1.1/Img/nuget%20install.png)

上のような画面が表示されるので、右上に見える[パッケージソース]を先ほど設定したローカルの物に合わせ、congame.hをインストールします。

使用したい.cppファイルの冒頭に以下のコードを記述することで、congame.libの機能が使えるようになります。

```cpp
#include <congame.h>

using namespace Congame;
```