# FilterUnitBerth 1.0

[配布ZIPをダウンロード](./FilterUnitBerth-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


**Materialize objectBoundingBox filter coordinates into actual user-space filter definitions, and withhold output if either native renderer changes pixels.**

A shared SVG filter can specify its region relative to the bounding box, and its primitive lengths can also be relative to that box. Merely switching both unit attributes to userSpaceOnUse changes the effect. A non-square 64×32 shape with stdDeviation=".0625" has horizontal/vertical deviations 4 and 2, not one isotropic value. This limited offline tool converts the filter region, explicit primitive subregions and supported length-valued filter primitives together for each selected object, shares exact identical converted structures and validates actual rendering.

The mathematical equivalence is separate from renderer equivalence. In our tests a mathematically correct conversion of a non-square offset/blur can differ in Inkscape but match librsvg. Other conversions show the opposite. No SVG is delivered for a measured rendering difference or an invisible selected source object. This is the safe behavior; the report and diagnostic previews explain the distinction.

## Run

Python 3.10+ standard library for inspection/planning. Gated export requires existing Inkscape CLI, Pillow and librsvg/Cairo/GLib native shared libraries (Linux ctypes ABI tested). No paid API, accounts or network. Dependencies are not bundled and retain their own licenses. Tested Inkscape 1.4, librsvg 2.60.0, Cairo 1.18.4.

    python3 filter_unit_berth.py inspect examples/binary-subregion/source.svg
    python3 filter_unit_berth.py plan examples/binary-subregion/source.svg examples/binary-subregion/plan.json
    python3 filter_unit_berth.py repair examples/binary-subregion/source.svg examples/binary-subregion/plan.json my-result

Open my-result/candidate.svg and read report.json. The plan/inspect commands only print JSON, not an SVG. For a known renderer difference:

    python3 filter_unit_berth.py repair examples/bbox-offset/source.svg examples/bbox-offset/plan.json my-hold

my-hold contains the report, with no candidate.svg; exit 2. Withheld examples include diagnostic *withheld* raster previews, not unapproved candidate vectors. Original SVG is never changed. The output directory must not exist.

Inspect's plan_template defaults to all filtered shapes, which you can reduce to 1–12 selected IDs:

    {
      "source_sha256": "<from inspect>",
      "objects": ["wide", "tall"]
    }

Selected IDs are exact and unique; source hash binds the plan. Unselected shapes keep their existing filter reference and all original definitions remain available. Output shape geometry, paint, local transform and order do not change. Only selected filter references and additions to defs are allowed, and reparse verifies that. The tool freezes selected filters for the current geometry; later resizing/moving local geometry can intentionally cease to follow the original relative effect. Simple placement transforms remain on the shapes, so local-coordinate filter behavior still follows them. This is not a dynamic animation/effect editor.

## Conversion model

For a shape's local geometric bbox (x0,y0,w,h), a point (u,v) in objectBoundingBox coordinates corresponds to (x0+w*u, y0+h*v); a length/delta pair corresponds to (w*du,h*dv), **without** bbox-origin translation. For filterUnits objectBoundingBox, interpret x/y/width/height fractions or percentages; use -10%,-10%,120%,120% defaults when absent. For userSpaceOnUse, viewport percentages are resolved against the known local root viewport. The output filter region is explicit absolute user-space coordinates.

For primitiveUnits objectBoundingBox:
- Convert any explicit primitive x/y/width/height subregion with the same point-versus-length distinction. Omitted entries remain omitted, respecting the SVG spec's input/filter-region-dependent defaults rather than materializing guesses.
- Gaussian stdDeviation and morphology radius are one-or-two numbers. Expand one number to two **before** applying w,h. Offset dx/dy scale separately. For user-space primitive input, numeric lengths remain in that frame.
- feDisplacementMap has a single scale for both axes. A nonzero bbox scalar generally cannot be represented by one user-space scalar for a non-square bbox; selected such cases HOLD. Square bbox or zero scale supported in the bounded mathematical model (native gate still required).
- The order of primitives, result names, in/in2 references, nonlength parameters and merge-node order remain. Standard inputs SourceGraphic/SourceAlpha and prior named results only; no forward reference or unsupported source.

Exact rational arithmetic and terminating numeric serialization. Converted definitions are keyed by exact normalized structure excluding id, including filter region, interpolation, primitive attributes and child order. Equal structures from even different source filters share one definition; a preexisting exactly matching explicit user-space definition is reused. The count of new definitions is minimum **within this exact structural equivalence model and existing exact matches**. Original definitions are intentionally retained, so no global post-prune minimum, no general mathematical equivalence of different DAGs, no size/speed claim.

## Native gate

Inkscape PNG export and independent librsvg rsvg_handle_render_document to a Cairo image surface. For each engine, compare source vs candidate on the full SVG and on each selected shape in place (remove other shapes, keep canvas, original defs and whole local transform), at 1x and 2x dimensions. Exact decoded RGBA component equality required, including alpha; selected isolated source must have nonzero-alpha pixels. The per-shape comparison protects against overlap hiding a difference. Compare each renderer against itself, not one renderer against another. No candidate if any comparison fails. Raster checks are finite for the stated renderers/versions, scales and actual supplied geometry. They do not prove all browser/print versions or future geometry. A renderer may implement the same mathematical model differently; preserving its actual pixels is a separate constraint. The plan-only command provides the geometry receipt without an SVG or approval.

## Supported profile

- Trusted UTF-8 static SVG ≤2 MiB, width/height integer 16..512, identical viewBox="0 0 W H". Leading plain defs of filters, then up to 64 direct shape elements (rect including rounded corners, circle, ellipse, polygon); all have distinct ASCII IDs and explicit #RRGGBB fill, optional fill-opacity/opacity. No stroke, nested group/viewports, CSS, script, text/font, images, gradients, masks, clip paths, external URLs, DTD/entities, XML stylesheet/processing instructions, animation, resource inheritance, unknown metadata. Filter URLs are strictly local #id; unfiltered shapes may omit filter. Source and final total filter count ≤64. At most 12 selected shapes. Nondegenerate local bbox, size ≤1024, origin magnitude ≤1024. Plain translates, nonzero scales, rotations and nonsingular matrix transforms with bounded numeric values; no skew shorthand or arbitrary dynamic transform. Local shape geometry uses unitless decimals, not percentages or physical font/print units. Regex-bounded finite decimal input (up to eight fractional digits), exact serialized result (up to 16 decimal places), defined output range.
- Filters explicitly or by SVG default use objectBoundingBox/userSpaceOnUse. Filter region positive and each coordinate/size magnitude ≤2048 after conversion. Primitive subregion dimensions nonnegative, magnitude ≤2048, bbox percentages/fractions or numeric user-space values. Explicit user-space primitive percentages withheld (filter region percentage handling is separate). Inkscape auto-region if present must be false; converted definitions explicitly set false. Nonempty primitive graph with ≤8 primitives.
- Supported primitives: feGaussianBlur (stdDeviation pair, edgeMode), feOffset, feMorphology (radius, erode/dilate), feFlood (#RRGGBB and opacity), feComposite, feBlend (normal/multiply/screen/darken/lighten), feColorMatrix, feMerge (up to 8 explicit feMergeNode in refs), feDisplacementMap (bounded square/zero scalar under bbox). Primitive length bounds blur/radius 0..64 user units, offset magnitude ≤512, displacement magnitude ≤128; limited numeric/nonlength attrs. Non-length operator syntax retained; standard SourceGraphic/SourceAlpha only; no external inputs, feTurbulence, convolution, lighting, tile, CSS filters, etc.
- Unsupported used definitions hold. Unused definitions are validated conservatively against a unit square; existing unselected non-square displacement is permitted for validation/render only, not transformed. This is intentionally a small filter-authoring handoff, not a sanitizer for untrusted SVG. No output for ambiguous/unsupported geometry, native errors, differing pixels or invisible selected source.
- Only verified local geometry is fixed; no promise to preserve XML formatting, namespace prefix spelling, textual attribute order or unrelated editor metadata. Original file unchanged. No raster image embedded in the output. Chromium was not available in the tested execution environment; no Chromium/browser visual claim.

## Measurements

- Exact independent affine-point oracle: 1,600 cases (1,590 non-square bboxes), 6,400 filter region + 6,400 explicit primitive subregion + 9,600 vector component comparisons, 57,600 DAG attribute checks. Displacement 360 further cases: 168 representable, 192 conservative anisotropy holds. Independent 200 sharing cases, 4,459 pairwise equality checks, 829 exact required new groups. All matched.
- Fourteen actual synthetic SVG cases: seven accepted (11 selected shapes, eight new defs, one exact existing def reused), 72 Inkscape/librsvg comparisons, **15,552,000 decoded RGBA pixels all exactly equal** including isolated shapes at both scales. Seven withheld: six renderer-discrepancy cases, one invisible source. All 136 comparisons total 29,376,000 pixels; no candidate for withheld SVGs.
- Actual pass fixtures include non-square 64×32 bbox: feFlood .25/.25/.5/.5 → explicit x=48,y=56,width=32,height=16, observed alpha bbox [48,56,80,72], 512 visible pixels in both actual engines. Morphology .0625 .125 → 4 4, observed dilated bbox [28,44,100,84], 2,880 visible pixels in both. One-number Gaussian .0625 → 4 2 with visibly anisotropic extent, exact decoded render match within each engine. User-space primitive graph, shape rotations/scales, different source filters sharing one clone, and existing exactly equivalent user-space definition reused with zero new definition also pass.
- Six discrepancy cases are substantive evidence of the need for the gate. For decimal bbox offset and blur, librsvg exactly agrees while Inkscape differs; decimal explicit subregion and morphology show Inkscape agreement while librsvg differs. Binary offset gives the same bbox in both forms but Inkscape source has 1,856 nonzero alpha pixels vs 2,048 candidate (librsvg both 2,048), so bbox-only verification would miss it. Measured strict failure totals 24,328 different pixels (across comparisons; Inkscape 22,672, librsvg 1,656). Naive offset comparison switching primitiveUnits without scaling dx/dy differs at 75,262 compared pixels. No attempt at renderer-specific non-equivalent workaround or tolerance is made.
- Seventeen input/math HOLD checks: hash, duplicate selection, missing object, XML stylesheet, DTD, external filter, unsupported primitive, forward input, duplicate result, zero bbox, invalid region, auto-region true, user-space primitive percentage, bad transform, unsupported shape, oversize blur, non-square nonzero displacement. Plus six native mismatch and invisible-source holds. These are expected safe stops, not silently produced SVGs.

Reproduce in fresh folders:

    python3 tests/test_oracle.py --output oracle-replay
    python3 tests/test_native.py --output native-replay
    python3 tests/test_alpha.py native-replay alpha-replay.json
    python3 tests/test_replay.py --output actual-example-replay

The shipped fourteen examples preserve actual reports. Seven passed examples contain candidate.svg; seven hold examples contain no candidate.svg, and previews mark unapproved rendered geometry with "-withheld". PNGs are synthetic transparent art converted without metadata. No music/audio.

## Primary sources and existing difference

- [W3C Filter Effects Level 1](https://www.w3.org/TR/filter-effects-1/) — filterUnits, primitiveUnits, primitive subregion defaults.
- [W3C SVG 1.1 Filters](https://www.w3.org/TR/SVG11/filters.html) — number/optional-number expansion under bbox units.
- [W3C SVG coordinate systems](https://www.w3.org/TR/SVG11/coords.html) — object bounding box coordinates.
- [Inkscape command-line export](https://wiki.inkscape.org/wiki/Using_the_Command_Line)
- [librsvg render_document](https://gnome.pages.gitlab.gnome.org/librsvg/Rsvg-2.0/method.Handle.render_document.html)

Existing SVG unit modes and renderers already implement these operations. This is a bounded coordinate materialization and source-preserving fail-closed workflow around them; it does not claim a new filter primitive, patentability, universal renderer agreement, superior rendering speed or market demand. Filter-margin enlargement and gradient-only unit conversions solve different tasks.

MIT. 日本語: README.ja.md.
