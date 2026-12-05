# 昼と夜をきりかえるやつ

`com.metlab.wld.daynight`

ワールド全体の「昼／夜」を全員で切り替える UdonSharp ギミックです。途中から入った人にも、今の状態が反映されます。
空（スカイボックス）は「今いる場所」ごとに変えられ、昼だけ／夜だけ表示するオブジェクトも一緒に切り替わります。

## 中身

| ファイル | 役割 |
| --- | --- |
| `MET_DayNightSystem` | 昼夜の状態（全員で同期）・今いる場所の判定・空の差し替え |
| `MET_SkyboxArea` | 場所1つ分（範囲の箱・昼／夜の空・その場所だけのオブジェクト） |
| `Editor/MET_DayNightSetup` | 作成メニュー |

## 使い方

1. メニュー `Tools > Metlab > 昼と夜をきりかえるやつ > 昼夜システムを作成` を実行する
   - `[MET]昼夜システム` ができる。「どのエリアにもいない時」の昼の空には、今の空が入る
   - 夜の空を設定する
2. 部屋ごとに空を変えたい場合は、部屋のオブジェクトを選んでから `Tools > Metlab > 昼と夜をきりかえるやつ > エリアを追加` を実行する
   - 部屋を囲む範囲の箱（BoxCollider）ができる。箱の中にいる間、その部屋の昼／夜の空になる
3. 昼だけ表示したいもの（照明など）・夜だけ表示したいものを、`[MET]昼夜システム` に登録する
4. ボタンなど別のギミックから、下のメソッドを呼んで切り替える

## 他のギミックから使う

| メソッド | 内容 |
| --- | --- |
| `GetIsNight()` | 今が夜か |
| `_RequestToggle()` | 全員の昼夜を反転 |
| `_RequestDay()` / `_RequestNightMode()` | 全員を昼／夜にする |

「切り替わりを知らせる相手」に入れた UdonBehaviour には、昼夜が変わるたびに `OnDayNightChanged` イベントが届きます。
最初に入った時の状態では届かないので、受け取る側は自分の `Start` でも `GetIsNight()` を見てください。

## スイッチから切り替える

昼夜の同期は `[MET]昼夜システム` がやるので、スイッチ側は **押した人の手元で** 上のメソッドを呼ぶだけで全員に反映されます。

### LuraSwitch2 の場合

スイッチ（`SwitchBase`）の **External モード** を使います。

| 項目 | 設定 |
| --- | --- |
| ■ SwitchMode > Mode | `External` |
| ■ External > External Script | `[MET]昼夜システム`（のオブジェクトをドラッグ） |
| ■ External > External Event Name | `_RequestToggle`（反転）／`_RequestDay`（昼）／`_RequestNightMode`（夜） |

- External モードは押した人の手元でイベントを送るだけなので、Sync Mode（Local／Global）は動作に影響しません
- Toggle モードは使わないでください。オブジェクトを直接 ON/OFF するだけで、昼夜システムの状態とずれます

### ほかのスイッチや自作ボタンの場合

「UdonBehaviour に SendCustomEvent を送る」機能があるものなら同じように使えます。自作するならこれだけです。

```csharp
using UdonSharp;
using UnityEngine;

public class MET_DayNightButton : UdonSharpBehaviour
{
    [SerializeField, Tooltip("[MET]昼夜システム")] private UdonSharpBehaviour dayNightSystem;

    public override void Interact()
    {
        if (dayNightSystem != null) dayNightSystem.SendCustomEvent("_RequestToggle");
    }
}
```

- **全員に送るタイプ（Global／SendCustomNetworkEvent）では呼べません**。`_` で始まるメソッドは SendCustomNetworkEvent で呼べないためです（ClientSim では動いてしまうので注意）。ローカル実行の設定にしてください
- 全員がそれぞれ実行する仕組みのスイッチで `_RequestToggle` を使うと、人数によって元に戻ってしまいます。その場合は何回呼んでも結果が同じ `_RequestDay`／`_RequestNightMode` を使ってください
- 昼だけ・夜だけのオブジェクトを、スイッチで直接 ON/OFF しないでください（次の切り替えで上書きされ、途中から入った人にも反映されません）
- `[MET]昼夜システム` 自体を無効にしないでください（今いる場所の判定が止まります）

## 注意

- 昼夜はワールド全体で1つです。エリアが変えるのは「その場所で使う空」だけで、場所ごとに昼夜が分かれるわけではありません
- エリアに登録した昼だけ／夜だけのオブジェクトは、エリアの中にいるかどうかに関係なく、全体の昼夜に合わせて切り替わります
- エリアの範囲が重なっている時は、エリア一覧の上にあるものが優先されます

## 必要なもの

- Unity 2022.3
- com.vrchat.worlds >=3.7.0

## ライセンス

MIT License（リポジトリ直下の LICENSE を参照）
