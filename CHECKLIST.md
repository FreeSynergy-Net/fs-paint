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
- [ ] 21.12. Contract and CI blocks in the manifest · Add the contract and CI blocks once the module contract has an id and the CI pin is chosen
- [ ] 21.12. Gallery program as description with detail block · The gallery program places a detail block instead of the picture view until the component exists, so it is honestly a list of pictures with facts; picture view, editing and formats stay cards
- [ ] 21.12. Gallery without images as working version · A list of pictures with their facts, without images, is acceptable only if named honestly as a working version; decision whether to ship it now (decision needed)
- [ ] 21.12. Message rows for paint texts · The message rows at the end of the forms file copy the text files so the window shows words; delete them when the host reads text objects (started)
- [ ] 21.12. Paint fails on block picture view · the paint program fails on the block picture view in the local starter
- [ ] 21.12. Paint program changelog and empty state · add a changelog with the next commit; empty-state branch landed as c9606ee3 or later
- [ ] 21.12. Paint program first gallery · list plus picture view, catalog offer with the picture, files and frontend modules
- [ ] 21.12. Paint program has a description only · Blinc paint capabilities fit; it waits for the picture module
- [ ] 21.12. Paint program not built · The paint program needs real building; queued after the writers program
- [ ] 21.12. Paint program order paint phase one then paint phase two · Paint paint phase one is a gallery with list and view; editing (paint phase two) comes much later
- [ ] 21.12. Paint start-line probe · paint main view empty on the released starter; the paint module picture version needs the cut of the paint program description
- [ ] 21.12. Picture bytes path cut · Pictures have facts but no bytes; a cut decides who stores the bytes, how a picture names its file and the rights, then a files adapter in the picture module
- [ ] 21.12. Picture list not in the tool catalog · the branch needs a picture module block and capability in the tool catalog, then a repin, then land and tag; the README still says no code yet
- [ ] 21.12. Picture type has no entry in the forms catalog · The picture source type has no entry in the forms file
- [ ] 21.12. Programs for paint, sound, draw, broadcast and messages re-made as descriptions · forms and sample data only
- [ ] 21.12. Raster images and photos program (no code yet) · Relevant to the Painting kind; image decoding must go through the format package, not the component
- [ ] 21.12. Raster surface and picture layers · Raster surface with tiny-skia and a picture module with layers (JPEG XL), OpenRaster import; the paint repo holds only a description
- [ ] 21.12. Real gallery needs the picture bytes steps · a real gallery view needs the steps of the picture bytes cut (P-1 to P-5); until then the release must not be called a gallery
- [ ] 21.12. Show works without images until files adapter · Until the files adapter exists, works show without images: the gallery lists names and facts only
- [ ] 21.12. Switch the paint program design to JPEG XL for pictures · Part of the draw-plan decisions.
- [ ] 21.12. Windows smoke test for paint · Confirm the release caller builds the x86_64 installer and the smoke test starts it on Windows
- [ ] 21.12. Paint program · Paint-like tasks go through PhotoCraft; named in the planned list
