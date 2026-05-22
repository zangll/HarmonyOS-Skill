# ArkTS卡片为组件添加动效
---
# ArkTS卡片为组件添加动效
ArkTS卡片开放了使用动画效果的能力，支持 [显式动画](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-explicit-animation) 、 [属性动画](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-animatorproperty) 、 [组件内转场](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-transition-animation-component) 能力。ArkTS卡片使用动画效果时具有以下限制：
**表1** 动效参数限制
| 名称 | 参数说明 | 限制描述 |
| --- | --- | --- |
| duration | 动画播放时长 | 限制最长的动效播放时长为1秒，当设置大于1秒的时间时，动效时长仍为1秒。 |
| tempo | 动画播放速度 | 卡片中禁止设置此参数，使用默认值1。 |
| delay | 动画延迟执行的时长 | 卡片中禁止设置此参数，使用默认值0毫秒。 |
| iterations | 动画播放次数 | 卡片中禁止设置此参数，使用默认值1次。 |
![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6e/v3/f_79KIxHSAKAin11tJ1FPA/note_3.0-zh-cn.png?HW-CC-KV=V1&HW-CC-Date=20260421T111006Z&HW-CC-Expire=86400&HW-CC-Sign=7C5EB54C6AADA79B61547264FADE93B47728023376E706F243944ED5ED96E134)
静态卡片不支持使用动效能力。
#### 组件自身动效
以下示例代码使用 [animation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-animatorproperty) 接口实现了按钮旋转的动画效果。
![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b1/v3/uAcxNCptRriZzK3ZgBFDbw/zh-cn_image_0000002543214324.gif?HW-CC-KV=V1&HW-CC-Date=20260421T111006Z&HW-CC-Expire=86400&HW-CC-Sign=7C05FFAE01D6B5C86F407636C9B4E77CA8975C538CF157436204AFF9FF1B5A20)
```
@Entry
@Component
struct AnimationCard {
  @State rotateAngle: number = 0;
  build() {
    Row() {
      Button('change rotate angle')
        .height('20%')
        .width('90%')
        .margin('5%')
        .onClick(() => {
          this.rotateAngle = (this.rotateAngle === 0 ? 90 : 0);
        })
        .rotate({ angle: this.rotateAngle })
        .animation({
          curve: Curve.EaseOut,
          playMode: PlayMode.Normal,
        })
    }.height('100%')
     .alignItems(VerticalAlign.Center)
  }
}
```
#### 组件转场动效
以下示例代码使用 [transition](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-transition-animation-component) 接口实现了在卡片内图片出现与消失的动画效果。
![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a4/v3/N4AHvW3JRdWyPvTT0rgK8w/zh-cn_image_0000002573854239.gif?HW-CC-KV=V1&HW-CC-Date=20260421T111006Z&HW-CC-Expire=86400&HW-CC-Sign=A2393C01B6089663C34EA0928C556361660B7D242FAF3D7BD3E942028DB4C2DE)
```
// entry/src/main/ets/widget/pages/TransitionEffectExample1.ets
@Entry
@Component
struct TransitionEffectExample1 {
  @State flag: boolean = true;
  @State show: string = 'show';
  build() {
    Column() {
      Button(this.show).width(80).height(30).margin(30)
        .onClick(() => {
          // 点击Button控制Image的显示和消失
          if (this.flag) {
            this.show = 'hide';
          } else {
            this.show = 'show';
          }
          this.flag = !this.flag;
        })
      if (this.flag) {
        // Image的显示和消失配置为相同的过渡效果（出现和消失互为逆过程）
        // 出现时从指定的透明度为0、绕z轴旋转180°的状态，变为默认的透明度为1、旋转角为0的状态，透明度与旋转动画时长都为1000ms
        // 消失时从默认的透明度为1、旋转角为0的状态，变为指定的透明度为0、绕z轴旋转180°的状态，透明度与旋转动画时长都为1000ms
        // $r('app.media.testImg')需要替换开发者所需的图像资源文件
        Image($r('app.media.testImg')).width(200).height(200)
          .transition(TransitionEffect.OPACITY.animation({ duration: 1000, curve: Curve.Ease }).combine(
            TransitionEffect.rotate({ z: 1, angle: 180 })
          ))
      }
    }.width('100%')
  }
}
```