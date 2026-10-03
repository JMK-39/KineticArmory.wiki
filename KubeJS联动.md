[English](KubeJS-Integration) | **简体中文**

# KubeJS 联动

安装 KubeJS 后可使用服务端事件：

```js
kineticarmoryEvents.armorSetChange(event => {
  console.info(`${event.getSetId()}: ${event.isActivated()}`)
})
```

事件提供 `getEntity()`、`getSetId()`、`isActivated()`、坐标和 `getDimension()`，用于报告套装激活变化；常规加成仍可直接在 GUI 中配置。
