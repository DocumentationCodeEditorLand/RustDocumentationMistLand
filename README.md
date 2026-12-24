# Mist - Rust documentation

The generated `rustdoc` tree for the `Mist` Element of
[Land](https://github.com/CodeEditorLand/Land), published as its API reference.

`doc/` is generated output: do not edit it by hand. Regenerate it from the Land
tree, where the crate lives:

```bash
Maintain Documentation Render --Only Mist
```

`doc/_headers` is the Cloudflare Pages policy that lets `editor.land` embed this
tree. It is written from `Element/Maintain/Configuration/Source/Documentation/_headers`, which
is the file to edit.
