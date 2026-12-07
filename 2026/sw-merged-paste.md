Title: Merged paste in Collabora Office Writer
Slug: sw-merged-paste
Category: collabora-office
Tags: en
Date: 2026-12-07T09:46:06+01:00

Merged paste, or "Paste -> Merge Formatting" on the UI in Writer gives the users a way to paste
their content that preserves the structure (tables, lists) but not the formatting when pasting from
an external application to Writer, except some Markdown-like light formatting.

## Motivation

Users use Paste in Writer many times in a way that the operation finishes, we provide an updated
rendering of the document, they notice the inconsistent result (not wanted font color, sans text in
a serif context, etc) and then they either immediately undo and redo the paste as plain text or they
select the pasted content and then pick Clear direct formatting.

If this situation is so frequent, we should make this easier on the UI.

## Results so far

The [the issue](https://github.com/CollaboraOnline/online/issues/16219) shows this is currently
available in Writer and you need to ask for it. In other words, it's not yet available in other
components and we don't have a setting to make this the default so far. But the followings work:

- The list structure is preserved, but the formatting is now consistent. Before:

[![Merged paste: limiting list properties from RTF, before](https://share.vmiklos.hu/blog/sw-merged-paste/list-before.png)](https://share.vmiklos.hu/blog/sw-merged-paste/list-before.png)

After:

[![Merged paste: limiting list properties from RTF, after](https://share.vmiklos.hu/blog/sw-merged-paste/list-after.png)](https://share.vmiklos.hu/blog/sw-merged-paste/list-after.png)

- Bullet list levels when copying from Impress to Writer. Source:

[![Merged paste: bullet list levels from Impress, source](https://share.vmiklos.hu/blog/sw-merged-paste/list-level-source.png)](https://share.vmiklos.hu/blog/sw-merged-paste/list-level-source.png)

Before:

[![Merged paste: bullet list levels from Impress, target, before](https://share.vmiklos.hu/blog/sw-merged-paste/list-level-before.png)](https://share.vmiklos.hu/blog/sw-merged-paste/list-level-before.png)

After:

[![Merged paste: bullet list levels from Impress, target, after](https://share.vmiklos.hu/blog/sw-merged-paste/list-level-after.png)](https://share.vmiklos.hu/blog/sw-merged-paste/list-level-after.png)

- Not losing the char props of content before/after the paste position on merged paste. Pasting
  normal+bold text in the middle of red text was like this before:

[![Merged paste: char props before the paste position, before](https://share.vmiklos.hu/blog/sw-merged-paste/before-char-props-before.png)](https://share.vmiklos.hu/blog/sw-merged-paste/before-char-props-before.png)

After:

[![Merged paste: char props before the paste position, after](https://share.vmiklos.hu/blog/sw-merged-paste/before-char-props-after.png)](https://share.vmiklos.hu/blog/sw-merged-paste/before-char-props-after.png)

- Fixing the not inherited red color of pasted content. So if I paste green+bold into red, the
  result before was:

[![Merged paste: char props in the pasted content, before](https://share.vmiklos.hu/blog/sw-merged-paste/char-props-pasted-before.png)](https://share.vmiklos.hu/blog/sw-merged-paste/char-props-pasted-before.png)

After:

[![Merged paste: char props in the pasted content, after](https://share.vmiklos.hu/blog/sw-merged-paste/char-props-pasted-after.png)](https://share.vmiklos.hu/blog/sw-merged-paste/char-props-pasted-after.png)

- Fixing the not inherited red color of pasted content with multiple pasted paragraphs. So If I
  pasted green+bold (multiple paragraphs) into red, then result was before:

[![Merged paste: multi-para char props in the pasted content, before](https://share.vmiklos.hu/blog/sw-merged-paste/multi-para-char-props-pasted-before.png)](https://share.vmiklos.hu/blog/sw-merged-paste/multi-para-char-props-pasted-before.png)

After:

[![Merged paste: multi-para char props in the pasted content, after](https://share.vmiklos.hu/blog/sw-merged-paste/multi-para-char-props-pasted-after.png)](https://share.vmiklos.hu/blog/sw-merged-paste/multi-para-char-props-pasted-after.png)

- Fixing inheriting, so char props from the hint of the paste position is copied to the pasted
  content. Before:

[![Merged paste: char props from hint in the pasted content, before](https://share.vmiklos.hu/blog/sw-merged-paste/char-props-from-hint-pasted-before.png)](https://share.vmiklos.hu/blog/sw-merged-paste/char-props-from-hint-pasted-before.png)

After:

[![Merged paste: char props from hint in the pasted content, after](https://share.vmiklos.hu/blog/sw-merged-paste/char-props-from-hint-pasted-after.png)](https://share.vmiklos.hu/blog/sw-merged-paste/char-props-from-hint-pasted-after.png)

- Fixing inheriting, so char props from the hint of the paste position are copied to all paragraphs
  of the pasted content. Pasting green+bold content, before:

[![Merged paste: multi-para char props from hint in the pasted content, before](https://share.vmiklos.hu/blog/sw-merged-paste/multi-para-char-props-from-hint-pasted-before.png)](https://share.vmiklos.hu/blog/sw-merged-paste/multi-para-char-props-from-hint-pasted-before.png)

After:

[![Merged paste: multi-para char props from hint in the pasted content, after](https://share.vmiklos.hu/blog/sw-merged-paste/multi-para-char-props-from-hint-pasted-after.png)](https://share.vmiklos.hu/blog/sw-merged-paste/multi-para-char-props-from-hint-pasted-after.png)

- Adding UI for this in Writer:

[![Merged paste: Writer UI](https://share.vmiklos.hu/blog/sw-merged-paste/ui.png)](https://share.vmiklos.hu/blog/sw-merged-paste/ui.png)


## How is this implemented?

If you would like to know a bit more about how this works, continue reading... :-)

As usual, the high-level problem was addressed by a series of small changes:

- [cool#16219 engine sw: add an initial merged paste mode](https://gerrit.collaboraoffice.com/plugins/gitiles/online/+/f19438dd9174471e4dae4e8287c327b26d75b9c8)
- [Related: cool#16219 engine sw HTML import: handle hidden text](https://gerrit.collaboraoffice.com/plugins/gitiles/online/+/eb9ca728e179aab3f51be4d96b02a03e502a1f87)
- [cool#16219 engine sw, merged paste: allow remaining needed character properties](https://gerrit.collaboraoffice.com/plugins/gitiles/online/+/53f951149b96c01dcb8c790f3b1cd5da531409fa)
- [cool#16219 engine sw, merged paste: limit paragraph properties](https://gerrit.collaboraoffice.com/plugins/gitiles/online/+/1c4ce98584f33c6e9d2b18afa582e680dd1dcc3a)
- [cool#16219 engine sw, merged paste: limit list properties](https://gerrit.collaboraoffice.com/plugins/gitiles/online/+/6cb247251617460c25943eada6ca3da88f2bf76f)
- [cool#16219 engine editeng: extend SvxNumberFormat::dumpAsXml()](https://gerrit.collaboraoffice.com/plugins/gitiles/online/+/5142f943dcff6e6599ff7f6e7f9f7448912ef9b4)
- [cool#16219 engine sw, merged paste: limit list horizontal spacing](https://gerrit.collaboraoffice.com/plugins/gitiles/online/+/7a6be7c3564c28f35cb844d7c60899f71211efac)
- [cool#16219 engine sd, RTF export: fix lost bullets of paragraphs](https://gerrit.collaboraoffice.com/plugins/gitiles/online/+/b7002f07f475ce4eb5cf7309dfe8e59ba21ecd7a)
- [cool#16219 engine sw, merged paste: turn a paragraph style into direct formatting](https://gerrit.collaboraoffice.com/plugins/gitiles/online/+/d13c1c9ad7a79614921583dad93698660f85eab6)
- [cool#16219 engine sw, merged paste: limit list properties from RTF](https://gerrit.collaboraoffice.com/plugins/gitiles/online/+/ad2c99e040e2594ca1bb06ffd330ea0b2602ec76)
- [cool#16219 engine sd, RTF export: fix lost list level of paragraphs](https://gerrit.collaboraoffice.com/plugins/gitiles/online/+/4e469dbeed73fe82c010ff5f5b02c89650791655)
- [cool#16219 engine sw, merged paste: keep all original char properties](https://gerrit.collaboraoffice.com/plugins/gitiles/online/+/0c584431377fdc5132432203883e34314f309445)
- [cool#16219 engine sw, merged paste: inherit char props from target para in pasted content](https://gerrit.collaboraoffice.com/plugins/gitiles/online/+/d7c804080c57d087ad24dcbb7411d4a6a138ac9f)
- [cool#16219 engine sw, merged paste: inherit char props in all pasted content](https://gerrit.collaboraoffice.com/plugins/gitiles/online/+/72da9f4c3584a912a2bd16a3977d1617b691c006)
- [cool#16219 engine sw, merged paste: inherit char props from the paste position's hint as well](https://gerrit.collaboraoffice.com/plugins/gitiles/online/+/5126f06eec75365fd1afd6063d62112d0ccc3b13)
- [cool#16219 engine sw, merged paste: inherit char props from the hint in all paras](https://gerrit.collaboraoffice.com/plugins/gitiles/online/+/7724d6e4ec839e44ec62bba67fa7912cb8f9fe1d)
- [cool#16219 browser: add UI to use merged paste](https://gerrit.collaboraoffice.com/plugins/gitiles/online/+/96f9bc572c9b1535e4fd46263c02a5b128360288)
- [cool#16219 engine sw, merged paste: keep headings from the source format](https://gerrit.collaboraoffice.com/plugins/gitiles/online/+/fa5a551dc294eb21dc4fc27e234770715dac2fd1)
- [cool#16217 engine sw, merged paste: shift source list level by target list level](https://gerrit.collaboraoffice.com/plugins/gitiles/online/+/05ce2019ec8779a79ab742fd7aff13d67d6a3f41)

Some of the above is also available in [slides
form](https://speakerdeck.com/vmiklos/sw-training-9-clipboard-2k26).

## Want to start using this?

You can get a development edition of Collabora Office for Web 26.04 and try it out yourself right
now: [try the development edition](https://www.collaboraonline.com/code/).
