# Wedding Vendor Check: Laravel package

Fake vendors copy portfolios. Check before you pay a deposit.

- [ ] `composer require` this package (or add it as a path repository).
- [ ] Set `FACESEEK_REF` in `.env`.
- [ ] Use the directive in a Blade view.

```bash
# resources/views/example.blade.php shows both directives
```

```html
<script src="https://www.faceseek.online/widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/face-search" target="_blank" rel="noopener">FaceSeek</a> — free reverse face search</p>
```

Related: FaceSeek's API resources page, https://www.faceseek.online/resources#api.

A similar-looking face is not proof of identity. Notes on responsible use: [docs/NOTES.md](docs/NOTES.md).

MIT.
