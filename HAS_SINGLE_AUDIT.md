# `has_single` Implementation Audit

## Overview

When `has_single => false`, a post type:
- Has no single post view URLs
- `get_permalink()` returns `false`
- Is still publicly queryable (REST API, Query Loop, etc.)
- `is_post_type_viewable()` still returns `true` (intentionally, for REST API compatibility)

This means any code that:
1. Uses `is_post_type_viewable()` to decide about single post links/URLs
2. Uses `get_permalink()` without checking for `false`

...may need to be updated.

---

## Places Using `is_post_type_viewable()` That Need Review

### Already Fixed
- [x] `src/wp-admin/includes/meta-boxes.php:65` - Preview button
- [x] `src/wp-admin/includes/class-wp-posts-list-table.php:1583` - View/Preview row actions

### Fixed

#### Sitemaps
- [x] `src/wp-includes/sitemaps/providers/class-wp-sitemaps-posts.php:40`
  - Excludes post types with `has_single => false` from sitemap

#### Edit Screen
- [x] `src/wp-admin/edit-form-advanced.php:116`
  - Preview/view links hidden when `has_single` is false

#### Preview Post Link
- [x] `src/wp-includes/link-template.php:1420` (in `get_preview_post_link()`)
  - Returns null when `has_single` is false

#### REST API
- [x] `src/wp-includes/rest-api/endpoints/class-wp-rest-posts-controller.php:672`
  - No "alternate" link header when `has_single` is false
- [x] `src/wp-includes/rest-api/endpoints/class-wp-rest-posts-controller.php:2118`
  - No `permalink_template`/`generated_slug` fields when `has_single` is false
- [x] `src/wp-includes/rest-api/endpoints/class-wp-rest-posts-controller.php:2510`
  - Schema excludes permalink fields when `has_single` is false

### Still To Review (Low Priority)

#### Quick Edit Slug Field
- [ ] `src/wp-admin/includes/class-wp-posts-list-table.php:1744`
  - **Issue:** Shows slug field in quick edit
  - **Decision needed:** Slug may still be useful even without single

### Probably OK (Not Single-Specific)

- `src/wp-includes/class-wp.php:314` - Query var registration (still needed for archives)
- `src/wp-includes/canonical.php:962` - Publicly viewable post types for search (archives still valid)
- `src/wp-includes/class-wp-post-type.php:725` - Query var setup (needed for archives)
- `src/wp-includes/rest-api/endpoints/class-wp-rest-post-types-controller.php:225` - Returns `viewable` flag (correct as-is)
- `src/wp-includes/general-template.php:2035` - Password form (edge case)
- `src/wp-includes/blocks.php:2709` - Block context (probably OK)
- `src/wp-includes/link-template.php:491` - Parent post permalink (edge case)
- `src/wp-includes/post.php:2549` - `is_post_publicly_viewable()` (uses viewable correctly)

---

## Strategy for Finding More Issues

### Search 1: Direct permalink usage without false check
```bash
grep -rn "get_permalink\|get_the_permalink" src/ --include="*.php" | grep -v "false"
```
Look for places that use permalink without checking return value.

### Search 2: URL generation for posts
```bash
grep -rn "href.*get_permalink\|href.*get_the_permalink" src/ --include="*.php"
```
These create links that would be broken.

### Search 3: Single-specific template functions
```bash
grep -rn "is_single\|is_singular" src/ --include="*.php"
```
These might assume all public post types have singles.

### Search 4: Rewrite rules
```bash
grep -rn "add_rewrite_rule\|add_permastruct" src/ --include="*.php"
```
Check if any hardcode single post rules.

---

## Recommended Fix Priority

### High Priority (Causes Broken Links/Bad UX)
1. Sitemaps - generates URLs that 404
2. Edit screen preview/view links - confusing UI
3. REST API link headers - broken alternate links

### Medium Priority (Minor UX Issues)
4. Preview post link function - returns unusable URL
5. Quick edit slug field - possibly confusing

### Low Priority (Edge Cases)
6. Other REST API response fields
7. Various template helpers

---

## Testing Checklist

After fixes, verify with `has_single => false` post type:

- [ ] No sitemap entries for the post type
- [ ] No "View" link in post list row actions
- [ ] No "Preview" button in publish metabox
- [ ] No preview/view links in edit screen header
- [ ] REST API response has no `link` for permalink
- [ ] REST API response has no `alternate` header
- [ ] Slug field behavior in quick edit (decide on expected behavior)
- [ ] Archive pages still work
- [ ] REST API queries still work
- [ ] Query Loop blocks still work
