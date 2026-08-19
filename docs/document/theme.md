# 主题定制

全局主题由 `OmniTheme` 写入 `AppStorage`，组件用 `@StorageLink(OmniTheme.KEY)` 读取。导入 `@wuba58/omni-ui` 时，`Index.ets` 会调用 `OmniTheme.init()`，把默认 `OmniThemeStyle` 放进 `AppStorage`。没有 Theme Provider，也没有 CSS 变量。

`OmniTheme`、`OmniThemeStyle`、`OmniThemeUtil` 从 `@wuba58/omni-ui` 导出。

## 设置主题

`OmniTheme.setThemeStyle` 每次都从 `getDefaultStyle()` 生成一份新对象，再用入参覆盖默认值里已有且为真的字段。未传入的字段会回到默认值，未知字段会被忽略。一次调用里需要带上所有要改的字段。

示例与仓库里 `entry/src/main/ets/pages/theme/OmniThemeDemoPage.ets` 的写法一致：

```text
import { OmniTheme, OmniThemeStyle } from '@wuba58/omni-ui'

@Entry
@Component
struct ThemeExample {
  @StorageLink(OmniTheme.KEY)
  baseStyle: OmniThemeStyle = OmniTheme.getDefaultStyle()
  colorText: string = '#44C2FF'

  build() {
    Column() {
      TextInput({ placeholder: '输入色值，如:#ff552e', text: this.colorText })
        .onChange((value: string) => {
          this.colorText = value
        })
      Button('确定')
        .backgroundColor(this.baseStyle.primary)
        .onClick(() => {
          OmniTheme.setThemeStyle({
            primary: this.colorText
          })
        })
      Button('重置')
        .onClick(() => {
          OmniTheme.setThemeStyle({
            primary: OmniTheme.getDefaultStyle().primary
          })
        })
    }
  }
}
```

同时改主题色和字号：

```text
OmniTheme.setThemeStyle({
  primary: '#44C2FF',
  fontSizeXs: 10,
  fontSizeSm: 12,
  fontSizeMd: 14,
  fontSizeLg: 16,
  fontSizeXl: 20
})
```

不传参数会写回默认主题：

```text
OmniTheme.setThemeStyle()
```

## OmniTheme

| 成员 | 类型 | 说明 |
|:---|:---|:---|
| `KEY` | `string` | AppStorage 键，值为 `'OMNI_THEME_KEY'` |
| `DEFAULT_PRIMARY_COLOR` | `string` | 默认主题色 `'#296DFF'` |
| `init()` | `() => void` | `AppStorage.setOrCreate(OmniTheme.KEY, OmniTheme.getDefaultStyle())`。包入口已调用 |
| `getDefaultStyle()` | `() => OmniThemeStyle` | 返回一份新的默认主题 |
| `setThemeStyle(styleData?)` | `(styleData?: Partial<OmniThemeStyle>) => void` | 按上一节规则写入 AppStorage |

## OmniThemeStyle

`OmniThemeStyle` 由 `OmniColorStyle` 和 `OmniFontStyle` 组成，字段如下。

| 字段 | 类型 | 默认值 | 说明 |
|:---|:---|:---|:---|
| `primary` | `number \| string` | `'#296DFF'` | 主题色 |
| `primaryColorWithOpacity` | `(opacity: number) => number \| string` | 对当前 `primary` 调透明度 | `setThemeStyle` 一般不用改这个函数 |
| `fontSizeXs` | `number \| string \| Resource` | `10` | Extra Small |
| `fontSizeSm` | `number \| string \| Resource` | `12` | Small |
| `fontSizeMd` | `number \| string \| Resource` | `14` | Medium |
| `fontSizeLg` | `number \| string \| Resource` | `16` | Large |
| `fontSizeXl` | `number \| string \| Resource` | `20` | Extra Large |

全局主题没有间距、圆角字段。圆角、边框等只出现在部分组件自己的 `theme` / `filterStyle` 上。

## OmniThemeUtil

| 方法 | 说明 |
|:---|:---|
| `colorWithOpacity(color, opacity)` | `color` 为 `number`（ARGB）或 `'#RRGGBB'` / `'#AARRGGBB'` / `rgba(...)` 字符串；`opacity` 为 `0`–`1`。数字色返回带 alpha 的 ARGB，字符串色返回 `rgba(...)`。其它格式会抛 `Error("Unsupported color format")` |

```text
import { OmniThemeUtil } from '@wuba58/omni-ui'

OmniThemeUtil.colorWithOpacity(Color.Blue, 0.3)
OmniThemeUtil.colorWithOpacity('#296DFF', 0.12)
```

筛选网格选中背景默认就是 `this.baseStyle.primaryColorWithOpacity(0.12)`。

## 读取当前主题

组件和业务页都用 `@StorageLink(OmniTheme.KEY)` 订阅，改主题后会刷新：

```text
@StorageLink(OmniTheme.KEY)
baseStyle: OmniThemeStyle = OmniTheme.getDefaultStyle()
```

## 使用全局主题的组件

这些组件通过 `@StorageLink(OmniTheme.KEY)` 读到 `baseStyle` 后，会把它当作未单独定制时的回退值：

| 组件 | 用到的字段 |
|:---|:---|
| OmniFilterBar | `primary`、`primaryColorWithOpacity`、`fontSizeMd`、`fontSizeLg` |
| OmniPageLoading | `primary`、`fontSizeLg` |
| OmniCalendar | `primary`、`primaryColorWithOpacity`、`fontSizeMd`、`fontSizeLg` |
| OmniDataPicker | `primary`、`fontSizeMd` |
| OmniAnchor | `primary` |
| OmniSearchV2 | `primary` |
| OmniSteps | `primary` |
| OmniTag | `fontSizeSm` |
| OmniNavigationBar | `fontSizeMd`、`fontSizeLg` |
| OmniCustomDialog | `fontSizeMd`、`fontSizeXl` |
| OmniToast | `fontSizeLg`（`theme.fontSize` 未设时） |
| OmniExpandableText | `fontSizeMd` |
| OmniAutoLineGrid | `fontSizeLg` |

`OmniGallery`、`OmniSummary`、`OmniFunnelChart` 里声明了 `@StorageLink(OmniTheme.KEY)`，源码里没有再用 `baseStyle`。

## 组件自己的 theme

部分组件除了全局 `OmniTheme`，还接收单次调用的样式对象：

| 组件 | 参数 / 方法 | 文档 |
|:---|:---|:---|
| OmniToast | `ToastOptions.theme`、`OmniToast.setTheme(theme: ToastTheme)` | [吐司Toast](/components/operatefeedback/toast) |
| OmniPageLoading / OmniLoading | `LoadingOptions.theme`（`LoadingTheme`） | [加载框Loading](/components/operatefeedback/loading) |
| OmniDataPicker | `PickerOptions.theme`（`PickerTheme`） | [单选/多选选择器DataPicker](/components/form/datapicker) |
| OmniFilterBar | `filterStyle`（`OmniFilterStyle`） | [筛选FilterBar](/components/view/filterbar) |

`ToastTheme` 从 `@wuba58/omni-ui` 导出。`OmniToast.setTheme` 只影响之后没有传 `theme` 的 toast。
