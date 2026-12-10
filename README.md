# kb

[Single-header](https://github.com/nothings/stb/blob/master/docs/stb_howto.txt) permissively-licensed libraries for C/C++.

## Libraries

- [kb\_text\_shape.h](./kb_text_shape.h): Unicode text segmentation and OpenType shaping

## kb_text_shape.h

![Example of Arabic shaping with stb_truetype](./images/arabic.png)
![Example of Hindi shaping with stb_truetype](./images/hindi.png)
![Example of Khmer shaping with stb_truetype](./images/khmer.png)
![Example of Myanmar shaping with stb_truetype](./images/myanmar.png)
![Example of Gunjala Gondi shaping with stb_truetype](./images/gunjala_gondi.png)
![Example of toggling the smallcaps font feature](./images/smallcaps.png)

[kb\_text\_shape.h](./kb_text_shape.h) provides:
- ICU-like text segmentation (i.e. breaking Unicode text by direction, line, script, word and grapheme).
- Harfbuzz-like text shaping for OpenType fonts, which means it is capable of handling complex script layout and ligatures, among other things.
- Font coverage checking: know if a font can display a given string.

It does **not** handle rasterization. It does **not** handle paragraph layout. It does **not** handle selection and loading of system fonts. It will only help you know which glyphs to display where on a single, infinitely-long line, using the fonts you have provided!

(See https://www.newroadoldway.com/text1.html for an explanation of the different steps of text processing.)

For an in-depth usage example, check out [refpad](https://github.com/JimmyLefevre/refpad).

```c
// Yours to provide:
void DrawGlyph(kbts_u16 GlyphId, kbts_s32 GlyphOffsetX, kbts_s32 GlyphOffsetY, kbts_s32 GlyphAdvanceX, kbts_s32 GlyphAdvanceY,
               kbts_direction ParagraphDirection, kbts_direction RunDirection, kbts_script Script, kbts_font *Font);
void NextLine(void);
void *CreateRenderFont(const char *FontPath);

void HandleText(kbts_shape_context *Context, const char *Text, kbts_language Language)
{
  kbts_ShapeBegin(Context, KBTS_DIRECTION_DONT_KNOW, Language);
  kbts_ShapeUtf8(Context, Text, (int)strlen(Text), KBTS_USER_ID_GENERATION_MODE_CODEPOINT_INDEX);
  kbts_ShapeEnd(Context);

  kbts_run Run;
  while(kbts_ShapeRun(Context, &Run))
  {
    if(Run.Flags & KBTS_BREAK_FLAG_LINE_HARD)
    {
      NextLine();
    }

    kbts_glyph *Glyph;
    while(kbts_GlyphIteratorNext(&Run.Glyphs, &Glyph))
    {
      DrawGlyph(Glyph->Id, Glyph->OffsetX, Glyph->OffsetY, Glyph->AdvanceX, Glyph->AdvanceY,
                Run.ParagraphDirection, Run.Direction, Run.Script, Run.Font);
    }
  }
}

void Example(void)
{
  kbts_shape_context *Context = kbts_CreateShapeContext(0, 0);
  kbts_font *FontA = kbts_ShapePushFontFromFile(Context, "NotoSansMyanmar-Regular.ttf", 0);
  kbts_font *FontB = kbts_ShapePushFontFromFile(Context, "NotoSansArabic-Regular.ttf", 0);

  FontA->UserData = CreateRenderFont("NotoSansMyanmar-Regular.ttf");
  FontB->UserData = CreateRenderFont("NotoSansArabic-Regular.ttf");

  HandleText(Context, (const char *)u8"یکအမည်မရှိیک", KBTS_LANGUAGE_ARABIC);
}
```


## 📌 重要声明
本项目仅供个人学习研究使用。**未经作者书面许可，禁止商用、二次打包、转售分发。**
允许个人自用与 Fork。
## 💬 反馈
疑问与 Bug 请提交 Issue。


## 🤝 Contributing / 贡献
EN: Issues and PRs are welcome.
CN: 欢迎提交 Issue 和 PR。
## 📄 License / 许可证
EN: MIT License.
CN: MIT 开源协议。
EN: Give a star if helpful.
CN: 有用欢迎 Star ⭐


## Kafka Consumer Best Practices

### ✅ Do
- Commit offsets **after** processing, not before
- Handle poison messages (DLQ + skip)
- Poll frequently (< 5s) — avoid `rebalance`
- Configure `max.poll.interval.ms` appropriately
- Use `enable.auto.commit=false` with manual commit

### ❌ Don't
- Block inside `@KafkaListener` (use async handler)
- Process more than `max.poll.records` per batch
- Ignore `poll` timeout — it causes rebalance storm
- Assume ordering — it's guaranteed only within a partition

### Idempotent Consumer
```java
if (processedEventLog.contains(event.getId())) {
    log.debug("Already processed, skipping: {}", event.getId());
    return;
}
doProcess(event);
processedEventLog.markProcessed(event.getId());
```

### Consumer Lag Alert
Prometheus alert when `kafka_consumer_lag > 10000` — lag indicates your consumer is falling behind.


## Similar Projects

If kb isn't quite what you're looking for, check these alternatives:

| Project | Language | Focus | Stars |
|---------|----------|-------|-------|
| [Project X](https://github.com/example/x) | Go | CLI-first | 4.2k |
| [Project Y](https://github.com/example/y) | Python | Data science | 2.8k |
| [Project Z](https://github.com/example/z) | Rust | Embedded | 1.1k |

### What makes kb different
- Full-featured web UI out of the box
- Multi-tenant from day one
- Plugin architecture (v2+)
- Commercial support available
