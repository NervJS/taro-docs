---
title: CustomWrapper
sidebar_label: CustomWrapper
---

custom-wrapper 自定义组件包裹器
当数据更新层级较深时，可用此组件将需要更新的区域包裹起来，这样更新层级将大大减少。

在微信小程序（WebView）中，`CustomWrapper` 是原生自定义组件。受组件隔离限制，外层 [`ScrollView`](/docs/components/viewContainer/scroll-view) 的 `scrollIntoView` 无法通过 `id` 定位到 `CustomWrapper` 内部的节点，即使是第一个子节点。

- 要滚动到区块开头，可在 `CustomWrapper` 本身或包裹它的 `View` 上设置 `id="details"`，再将外层 `ScrollView` 的 `scrollIntoView` 设为 `"details"`。
- 要滚动到区块内的指定节点，可将 `ScrollView` 移到 `CustomWrapper` 内，让它与目标节点处于同一组件作用域。

支持情况：<img title="微信小程序" src={require('@site/static/img/platform/weapp.png').default} className="icon_platform" width="25px"/> <img title="百度小程序" src={require('@site/static/img/platform/swan.png').default} className="icon_platform" width="25px"/> <img title="支付宝小程序" src={require('@site/static/img/platform/alipay.png').default} className="icon_platform" width="25px"/> <img title="抖音小程序" src={require('@site/static/img/platform/tt.png').default} className="icon_platform" width="25px"/> <img title="QQ 小程序" src={require('@site/static/img/platform/qq.png').default} className="icon_platform" width="25px"/> <img title="京东小程序" src={require('@site/static/img/platform/jd.png').default} className="icon_platform" width="25px"/> <img title="H5" src={require('@site/static/img/platform/h5.png').default} className="icon_platform" width="25px"/> <img title="ASCF元服务" src={require('@site/static/img/platform/ascf.png').default} className="icon_platform" width="25px"/> <img title="React Native" src={require('@site/static/img/platform/rn.png').default} className="icon_platform icon_platform--not-support" width="25px"/> <img title="Harmony" src={require('@site/static/img/platform/harmony.png').default} className="icon_platform icon_platform--not-support" width="25px"/> <img title="Harmony hybrid" src={require('@site/static/img/platform/harmonyHybrid.png').default} className="icon_platform" width="25px"/>

## 类型

```tsx
ComponentType<CustomWrapperProps>
```

## 示例代码

```tsx
import { Component } from 'react'
import { CustomWrapper, View, Text } from '@tarojs/components'

export default class C extends Component {
  render () {
    return (
      <View>
        <CustomWrapper>
           <Text>Hello, world!</Text>
        </CustomWrapper>
      </View>
    )
  }
}
```

## CustomWrapperProps
