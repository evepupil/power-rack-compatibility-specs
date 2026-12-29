---
license: mit
pretty_name: Power Rack and Attachment Compatibility Specs
language:
- en
tags:
- power rack
- home gym
- squat rack
- fitness equipment
- compatibility
- open data
- specifications
size_categories:
- n<1K
configs:
- config_name: racks
  data_files:
  - split: train
    path: racks.csv
  default: true
- config_name: attachments
  data_files:
  - split: train
    path: attachments.csv
- config_name: compatibility-overrides
  data_files:
  - split: train
    path: compatibility-overrides.csv
- config_name: sources
  data_files:
  - split: train
    path: sources.csv
---

# Power Rack and Attachment Compatibility Specs

Citation-backed physical interface specifications for 90 power racks and 163 rack attachments across North American, European and Asian home-gym brands (Rogue, REP, Titan, Bells of Steel, PRx, ATX, Eleiko, Force USA, Giant Lifting, Mikolo and more). Measurements use true millimeter dimensions (76.2mm vs 75.0mm uprights, hole diameter, pin clearance, 50.8mm vs 50.0mm spacing, inside width), paired with 41 community-verified cross-brand compatibility overrides and 346 manufacturer source records. Source: https://powerrackwiki.com

Source: [PowerRackWiki](https://powerrackwiki.com/) · [Data page](https://powerrackwiki.com/data/)

## Files

| File | Format | Rows | Size (KB) |
|---|---|---|---|
| `racks.csv` | csv | 90 | 33 |
| `attachments.csv` | csv | 163 | 55 |
| `compatibility-overrides.csv` | csv | 41 | 15 |
| `sources.csv` | csv | 346 | 83 |
| `power-rack-specs.json` | json | 163 | 635 |
| `schema.json` | json | 1 | 3 |

## Schema

### `racks.csv`

| Column | Type | Empty | Examples |
|---|---|---|---|
| `slug` | string | 0% | `atx-hrx-750`, `atx-hrx-820`, `atx-prx-655` |
| `brand_slug` | string | 0% | `atx-fitness`, `bells-of-steel`, `eleiko` |
| `brand_name` | string | 0% | `ATX Fitness`, `Bells of Steel`, `Eleiko` |
| `country_code` | string | 0% | `DE`, `CA`, `SE` |
| `series_id` | string | 0% | `atx-700-series`, `atx-800-series`, `atx-600-series` |
| `series_name` | string | 0% | `700 Series`, `800 Series`, `600 Series` |
| `generation` | string | 0% | `Current`, `Gen 1 Powder`, `Gen 1 Stainless` |
| `model_name` | string | 0% | `HRX-750 Half Rack`, `HRX-820 Half Rack`, `PRX-655 SD Power Rack` |
| `structure_type` | string | 0% | `half_rack`, `four_post`, `six_post` |
| `availability` | string | 0% | `current`, `discontinued` |
| `tube_front_mm` | number | 0% | `70`, `80`, `60` |
| `tube_side_mm` | number | 0% | `70`, `80`, `60` |
| `tube_width_nominal` | string | 0% | `70×70mm`, `80×80mm`, `60×60mm` |
| `steel_gauge` | string | 0% | `3.0mm`, `11-gauge`, `12-gauge` |
| `hole_diameter_mm` | number | 0% | `21`, `15.875`, `25.4` |
| `hole_diameter_nominal` | string | 0% | `21mm`, `5/8"`, `1"` |
| `hole_clearance_mm` | number | 0% | `0.5`, `0.6`, `0.4` |
| `hole_spacing_main_mm` | number | 0% | `50`, `50.8`, `25` |
| `hole_spacing_bench_mm` | number | 57% | `25`, `25.4` |
| `hole_faces` | integer | 0% | `4`, `2` |
| `has_keyhole_slots` | boolean | 0% | `false`, `true` |
| `keyhole_pin_mm` | number | 88% | `15.875` |
| `inside_width_mm` | number | 7% | `1090`, `1070`, `1092.2` |
| `outside_width_mm` | number | 11% | `1230`, `1210`, `1244.6` |
| `has_bottom_gusset` | boolean | 0% | `false`, `true` |
| `gusset_blocked_holes` | integer | 0% | `0`, `3` |
| `is_proprietary_frame` | boolean | 0% | `false`, `true` |
| `weight_capacity_kg` | number | 4% | `600`, `1000`, `800` |
| `anchor_required` | boolean | 0% | `false`, `true` |
| `variant_count` | integer | 0% | `1`, `2`, `3` |
| `min_height_mm` | number | 0% | `2240`, `2370`, `2150` |
| `max_height_mm` | number | 0% | `2240`, `2370`, `2150` |
| `min_depth_mm` | number | 0% | `800`, `900`, `750` |
| `max_depth_mm` | number | 0% | `800`, `900`, `750` |
| `min_msrp_cents` | integer | 4% | `76900`, `104900`, `72900` |
| `currency` | string | 0% | `EUR`, `USD` |
| `confidence` | string | 0% | `official_spec` |
| `source_url` | string | 0% | `https://klubfitness.pl/de/halbschranke-…`, `https://klubfitness.pl/en/atx-hrx-810-h…`, `https://klubfitness.pl/en/atxprx-655-sd…` |
| `last_verified_at` | date | 0% | `2026-12-25`, `2026-12-24` |

### `attachments.csv`

| Column | Type | Empty | Examples |
|---|---|---|---|
| `slug` | string | 0% | `abmat-barbell-bomb-landmine-grip`, `abmat-pivot-pad`, `abmat-split-squat-pad` |
| `brand_slug` | string | 0% | `abmat`, `atx-fitness`, `bells-of-steel` |
| `brand_name` | string | 0% | `AbMat`, `ATX Fitness`, `Bells of Steel` |
| `name` | string | 0% | `AbMat Barbell Bomb & Landmine Grip`, `AbMat Pivot Pad`, `AbMat Split Squat Pad` |
| `category` | string | 0% | `landmine`, `leg_roller`, `j_cup` |
| `mount_type` | string | 0% | `proprietary`, `wrap_3_side`, `pin_only` |
| `pin_diameter_mm` | number | 6% | `20`, `15.875`, `25.4` |
| `pin_diameter_nominal` | string | 6% | `20mm`, `5/8"`, `1"` |
| `pin_count` | integer | 0% | `0`, `1`, `2` |
| `pin_center_span_mm` | number | 80% | `100`, `203.2`, `101.6` |
| `target_tube_front_mm` | number | 3% | `70`, `80`, `60` |
| `target_tube_side_mm` | number | 3% | `70`, `80`, `60` |
| `target_tube_nominal` | string | 3% | `70×70mm`, `80×80mm`, `60×60mm` |
| `target_inside_width_mm` | number | 98% | `1066.8`, `1075`, `725` |
| `requires_4_sided_holes` | boolean | 0% | `false`, `true` |
| `uhmw_lined` | boolean | 0% | `false`, `true` |
| `is_safety_critical` | boolean | 0% | `false`, `true` |
| `downgrade_single_pin_ok` | boolean | 0% | `false`, `true` |
| `weight_capacity_kg` | number | 46% | `450`, `250`, `500` |
| `msrp_cents` | integer | 4% | `6500`, `10500`, `2000` |
| `currency` | string | 0% | `USD`, `EUR` |
| `regions` | string | 0% | `NA`, `EU`, `EU\|NA\|UK\|JP` |
| `availability` | string | 0% | `current`, `discontinued` |
| `confidence` | string | 0% | `official_spec`, `caliper_measured`, `community_verified` |
| `product_url` | string | 0% | `https://abmat.com/products/barbell-bomb…`, `https://abmat.com/products/pivot-pad`, `https://abmat.com/products/split-squat-…` |
| `source_url` | string | 0% | `https://abmat.com/products/barbell-bomb…`, `https://abmat.com/products/pivot-pad`, `https://abmat.com/products/split-squat-…` |
| `last_verified_at` | date | 0% | `2026-12-25`, `2026-12-24` |

### `compatibility-overrides.csv`

| Column | Type | Empty | Examples |
|---|---|---|---|
| `id` | string | 0% | `major-override-flex-arms-b52-std`, `major-override-flex-arms-f22-std`, `major-override-leg-holder-b17` |
| `rack_series_id` | string | 0% | `major-fitness-2x3-std`, `major-fitness-2x3-pro`, `mikolo-p5-3x3` |
| `rack_model_slug` | string | 71% | `major-fitness-b52`, `major-fitness-f22`, `major-fitness-b17` |
| `attachment_slug` | string | 0% | `major-fitness-flex-arms`, `major-fitness-leg-holder`, `mikolo-adjustable-lever-arms-3x3` |
| `level` | string | 0% | `L4_incompatible`, `L1_exact_fit`, `L3_adapter_required` |
| `reason_code` | string | 0% | `proprietary_frame`, `exact_match`, `pin_larger_than_hole` |
| `recommended_shim_mm` | number | 85% | `0.45` |
| `adapter_note` | string | 78% | `Mount on Manticore upright side keyhole…`, `Side-mount using Manticore keyhole slot…`, `5/8" pins sit loose inside V1 1" holes;…` |
| `safety_warning_code` | string | 80% | `safety_critical_adapter_load_limit`, `safety_critical_play_verify_rating` |
| `explanation` | string | 0% | `Flex Arms require the dual-stack pulley…`, `Flex Arms explicitly fit only B52 Pro a…`, `Official compatibility list for the sta…` |
| `confidence` | string | 0% | `official_spec`, `community_verified`, `caliper_measured` |
| `source_kind` | string | 0% | `official`, `community`, `caliper` |
| `source_url` | string | 0% | `https://majorfitness.com/products/flex-…`, `https://majorfitness.com/products/flex-…`, `https://majorfitness.com/products/leg-h…` |
| `last_verified_at` | date | 0% | `2026-12-24` |

### `sources.csv`

| Column | Type | Empty | Examples |
|---|---|---|---|
| `id` | string | 0% | `src-att-abmat-barbell-bomb-landmine-grip`, `src-att-abmat-pivot-pad`, `src-att-abmat-split-squat-pad` |
| `entity_type` | string | 0% | `attachment`, `rack_series`, `rack_model` |
| `entity_id` | string | 0% | `abmat-barbell-bomb-landmine-grip`, `abmat-pivot-pad`, `abmat-split-squat-pad` |
| `field_name` | string | 0% | `product_url`, `hole_spacing_bench_mm`, `tube_front_mm` |
| `source_kind` | string | 0% | `official`, `caliper`, `retailer` |
| `confidence` | string | 0% | `official_spec`, `caliper_measured`, `community_verified` |
| `source_url` | string | 0% | `https://abmat.com/products/barbell-bomb…`, `https://abmat.com/products/pivot-pad`, `https://abmat.com/products/split-squat-…` |
| `checked_at` | date | 0% | `2026-12-25`, `2026-12-24` |
| `raw_value` | string | 28% | `6500`, `10500`, `2000` |
| `excerpt` | string | 60% | `Portable landmine base and ergonomic ha…`, `Universal barbell hip-thrust and pivot …`, `Universal hexagonal foam pad that slide…` |

### `power-rack-specs.json`

Top-level keys: schema_version (integer), license (string), source_url (string), generated_at (string), datasets (object), brands (16 items), rack_series (39 items), rack_models (90 items), rack_variants (143 items), attachments (163 items), compatibility_overrides (41 items), sources (54 items), derived (object). The columns below describe `attachments`.

| Column | Type | Empty | Examples |
|---|---|---|---|
| `slug` | string | 0% | `abmat-barbell-bomb-landmine-grip`, `abmat-pivot-pad`, `abmat-split-squat-pad` |
| `brand_slug` | string | 0% | `abmat`, `atx-fitness`, `bells-of-steel` |
| `name` | string | 0% | `AbMat Barbell Bomb & Landmine Grip`, `AbMat Pivot Pad`, `AbMat Split Squat Pad` |
| `category` | string | 0% | `landmine`, `leg_roller`, `j_cup` |
| `mount_type` | string | 0% | `proprietary`, `wrap_3_side`, `pin_only` |
| `pin_diameter_mm` | number | 6% | `20`, `15.875`, `25.4` |
| `pin_count` | integer | 0% | `0`, `1`, `2` |
| `pin_center_span_mm` | number | 80% | `100`, `203.2`, `101.6` |
| `target_tube_front_mm` | number | 3% | `70`, `80`, `60` |
| `target_tube_side_mm` | number | 3% | `70`, `80`, `60` |
| `target_inside_width_mm` | number | 98% | `1066.8`, `1075`, `725` |
| `requires_4_sided_holes` | boolean | 0% | `False`, `True` |
| `uhmw_lined` | boolean | 0% | `False`, `True` |
| `is_safety_critical` | boolean | 0% | `False`, `True` |
| `downgrade_single_pin_ok` | boolean | 0% | `False`, `True` |
| `weight_capacity_kg` | number | 46% | `450`, `250`, `500` |
| `msrp_cents` | integer | 4% | `6500`, `10500`, `2000` |
| `currency` | string | 0% | `USD`, `EUR` |
| `regions` | array | 0% | `["NA"]`, `["EU"]`, `["EU", "NA", "UK", "JP"]` |
| `product_url` | string | 0% | `https://abmat.com/products/barbell-bomb…`, `https://abmat.com/products/pivot-pad`, `https://abmat.com/products/split-squat-…` |
| `availability` | string | 0% | `current`, `discontinued` |
| `confidence` | string | 0% | `official_spec`, `caliper_measured`, `community_verified` |
| `source_url` | string | 0% | `https://abmat.com/products/barbell-bomb…`, `https://abmat.com/products/pivot-pad`, `https://abmat.com/products/split-squat-…` |
| `source_kind` | string | 0% | `official`, `retailer`, `caliper` |
| `last_verified_at` | string | 0% | `2026-12-25`, `2026-12-24` |
| `notes` | string | 66% | `Portable landmine base and ergonomic ha…`, `Universal barbell hip-thrust and pivot …`, `Universal hexagonal foam pad that slide…` |
| `missing_fields` | object | 65% | `{}`, `{"weight_capacity_kg": {"reason": "undi…`, `{"weight_capacity_kg": {"reason": "undi…` |
| `image_sha256` | string | 0% | `cc5bb7fb2426c5d2f31794bba4c5d8b3811e026…`, `75fc9a05354dd5706df2d2f048f15e146dc98f2…`, `44d462c250ba840ade6afa378602546a665b0da…` |
| `image_public_path` | string | 0% | `/catalog-images/cc5bb7fb2426c5d2f31794b…`, `/catalog-images/75fc9a05354dd5706df2d2f…`, `/catalog-images/44d462c250ba840ade6afa3…` |
| `image_alt` | string | 0% | `AbMat Barbell Bomb & Landmine Grip`, `AbMat Pivot Pad`, `AbMat Split Squat Pad` |
| `image_meta` | object | 0% | `{"src": "/catalog-images/cc5bb7fb2426c5…`, `{"src": "/catalog-images/75fc9a05354dd5…`, `{"src": "/catalog-images/44d462c250ba84…` |
| `pin_diameter_nominal` | string | 6% | `20mm`, `5/8"`, `1"` |
| `target_tube_nominal` | string | 3% | `70×70mm`, `80×80mm`, `60×60mm` |

### `schema.json`

Top-level keys: $schema (string), $id (string), title (string), description (string), type (string), required (11 items), properties (object).

## How it is collected and updated

PowerRackWiki collects and verifies these values and publishes them as open data at https://powerrackwiki.com/data/. This dataset is a copy of those files, downloaded from the live site. A script checks the site on a schedule (weekly) and publishes a new version only when the file contents change.

## License

[MIT License](https://opensource.org/licenses/MIT). Please attribute the data to the source site:

> Data from PowerRackWiki (https://powerrackwiki.com)

## Citation

```bibtex
@misc{power_rack_compatibility_specs_2026,
  title        = {Power Rack and Attachment Compatibility Specs},
  author       = {{PowerRackWiki}},
  year         = {2026},
  howpublished = {\url{https://powerrackwiki.com/}},
  note         = {Dataset, data published at https://powerrackwiki.com/data/}
}
```

## Last updated

Data last changed on 2026-12-29.

Row counts: `racks.csv` 90, `attachments.csv` 163, `compatibility-overrides.csv` 41, `sources.csv` 346, `power-rack-specs.json` 163, `schema.json` 1.

## Also available on

- [GitHub](https://github.com/evepupil/power-rack-compatibility-specs)
- [Hugging Face](https://huggingface.co/datasets/evepupil/power-rack-compatibility-specs)
- [Kaggle](https://www.kaggle.com/datasets/yeton92479/power-rack-compatibility-specs)
