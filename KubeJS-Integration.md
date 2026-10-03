**English** | [简体中文](KubeJS联动)

# KubeJS integration

With KubeJS installed, use this server event:

```js
kineticarmoryEvents.armorSetChange(event => {
  console.info(`${event.getSetId()}: ${event.isActivated()}`)
})
```

The event exposes `getEntity()`, `getSetId()`, `isActivated()`, coordinates, and `getDimension()`. It reports set activation changes; normal bonus definitions remain editable through the GUI.
