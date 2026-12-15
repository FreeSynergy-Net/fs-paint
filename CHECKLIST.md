# Checklist fs-paint

The program is a description over `fs-module-picture` (rule 12): no code here, ever. Slice P1 = gallery and one picture, read only.

- [ ] Until the files adapter exists (fs-module-files stores bytes and returns a reference), works show without images: the gallery lists names and facts only (3d N1)
- [ ] fs-module-picture has bodies, the catalog (`picture.list`, `picture.get`, forms `rows` and `single-record`) and samples, and is merged to main (c6, MB-2: now branch `unreviewed/pi1a-init`, interface commit becba199); then pin its tag in scaffold.toml
- [ ] Component `picture-view` (one raster picture, zoom, pan; needs the file bytes by reference): not built, no rev (owner: c4); name its rev in scaffold.toml
- [ ] Forms/block catalog: register blocks `picture-view` and `list`, check P1 with `fs-starter --sample-data --picture` (owner: c2)
- [ ] fs-blueprint catalog knows the module `picture` and the capability `picture` in `schema/capabilities.txt` (owner: c1; keys: c3)
- [ ] Sample data: a fixed source id in fs-module-picture (like `recipe.sample`), then replace the `[sample]` block here by a `[[sample.set]]` pointing to it
- [ ] The program opens as the command `fs-paint`: the starter must start `fs-forms-run` with this blueprint (owner: forms)
- [ ] P2 editing: brushes, layers, selections, filters, undo (undo is Scaffold's): engine behind our traits in a module/lib; candidates and licence notes in `.scratch/c6/area-paint.md` (hokusai, tiny-skia, image, imageproc; JPEG XL decode jxl-oxide, encode zune-jpegxl; avoid GPL jpegxl-rs; ArtCraft photocraft crates only as unpublished adapters, CUT-artcraft-adapters)
- [ ] Image formats in and out through the format directory (JPEG XL is the stored standard, PNG/JPEG/WebP read and export), never in this repo
- [ ] Privacy: strip or ask before EXIF/XMP leave the person's store (card in fs-module-picture)
- [ ] Windows: the release caller builds the x86_64 MSI (data kind); confirm the smoke test starts it there
- [ ] Add `[contract]` and `[ci]` blocks of scaffold.toml once the module contract has an id and the CI pin is chosen
- [ ] The window opens on the real host (starter main 0.7.0, forms 0.9.0) with `navigation = "list-detail"` and the list as `grid`; the main place still names the block `picture-view`, which the components contract does not have yet (host-error-block-unknown; owner: components). Put the picture view back on it when it exists (16.12.2026)
- [ ] The `[[message]]` rows at the end of the forms file copy texts/*.mf2 so the window shows words, not keys (16.12.2026); delete them when the host reads the text objects of `texts/` (CUT-text-objects reader; owner: forms)
