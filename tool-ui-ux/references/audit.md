# 盘点与阈值（Step 3、Step 7 用）

## 改造前：四个数字

```bash
# 1) 裸色值（令牌定义处之外都应该为 0）
rg -n --no-heading '#[0-9a-fA-F]{6,8}\b|0x[0-9a-fA-F]{6,8}\b' <src> | wc -l

# 2) 散落像素（同一语义的间距写法越多，越难统一）
rg -n --no-heading 'px\([0-9.]+' <src> | sed 's/.*px\((.*\)/\1/' | sort | uniq -c | sort -rn | head

# 3) 观感词命名的令牌（bg / muted / accent / fg 这类）
rg -n 'pub (bg|muted|accent|fg|text2|dim)' <主题文件>

# 4) 同一控件的形态数（按钮变体、输入框样式）
rg -n 'enum ButtonVariant|ButtonVariant::' <src> | sort -u | wc -l
```

把这四个数字写下来，交付时成对给出「改造前 → 改造后」。

## 改造后：必须达标的阈值

| 指标 | 阈值 | 怎么测 |
|---|---|---|
| 正文对比度 | ≥ 4.5:1（大字号 ≥ 3:1） | 单测里算相对亮度比，跑一次 `cargo test` / `npm test` 留 `N passed` |
| 次要文字对比度 | ≥ 3:1，且不低于正文一档 | 同上 |
| 禁用态文字 | ≥ 4.5:1（禁用也要读得出） | 同上 |
| 每屏 filled 按钮 | ≤ 1 | `rg 'ButtonVariant::Primary'` 逐屏数 |
| 控件高度 | 常规 40dp / 紧凑 32dp 两档 | `rg 'CONTROL_H'` 看是否有第三种高度 |
| 圆角 | 3~4 档（小 8 / 中 12 / 大 16） | `rg 'rounded\('` 统计不同值 |
| 最小窗口下的主操作 | 首屏可见，或页面有滚动提示 | 最小尺寸截图逐页看 |

## 对比度断言样例（Rust）

```rust
#[test]
fn key_text_pairs_meet_wcag_aa() {
    for mode in [ThemeMode::Dark, ThemeMode::Light] {
        let t = Theme::of(mode);
        for (name, fg, bg) in [
            ("on_surface / surface", t.on_surface, t.surface),
            ("on_surface_variant / surface", t.on_surface_variant, t.surface),
            ("on_primary / primary", t.on_primary, t.primary),
            ("on_disabled / disabled_container", t.on_disabled, t.disabled_container),
        ] {
            let ratio = contrast_ratio(fg, bg);
            assert!(ratio >= 4.5, "{mode:?} {name} 对比度 {ratio:.2} < 4.5");
        }
    }
}
```

## 证据四条

1. 门禁退出码：`fmt=0`、`lint=0`、`test=0`，并贴出 `N passed / 0 failed`。
2. 截图：同尺寸、同主题，改造前后各一份；路径写进报告。
3. 哈希：构建产物与截图各自的 sha256，证明截图来自这次构建。
4. 进程：部署后 `ps` 里跑的是新二进制（按真实可执行路径比对，不看时间戳）。

## 拿不到证据怎么说

「这一步没做，因为 <原因>；替代证据是 <单测/日志>」——不要含糊成「基本验证过了」。
