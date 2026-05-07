# Gutenberg PR Plan: Support `has_single` Post Type Property

## Context

WordPress Core Trac #37376 adds a `has_single` property to `register_post_type()`. When `has_single` is `false`:
- `get_permalink()` and `get_the_permalink()` return `false`
- No rewrite rules are created for single post views
- The post type remains publicly queryable (REST API, Query Loop blocks still work)

This PR updates blocks to gracefully handle post types where `has_single => false`.

## Related

- Trac Ticket: https://core.trac.wordpress.org/ticket/37376
- Core PR: [link to core PR when created]

## Changes Required

### 1. `packages/block-library/src/post-title/index.php`

**Current:** Always wraps title in `<a>` when `isLink` is true.

**Change:** Check if `get_the_permalink()` returns a value before linking.

```php
if ( isset( $attributes['isLink'] ) && $attributes['isLink'] ) {
    $permalink = get_the_permalink( $block->context['postId'] );
    if ( $permalink ) {
        $rel   = ! empty( $attributes['rel'] ) ? 'rel="' . esc_attr( $attributes['rel'] ) . '"' : '';
        $title = sprintf( '<a href="%1$s" target="%2$s" %3$s>%4$s</a>', esc_url( $permalink ), esc_attr( $attributes['linkTarget'] ), $rel, $title );
    }
}
```

### 2. `packages/block-library/src/post-excerpt/index.php`

**Current:** Always creates "more" link when `moreText` attribute is set.

**Change:** Only create link if permalink exists.

```php
$more_text = '';
if ( ! empty( $attributes['moreText'] ) ) {
    $permalink = get_the_permalink( $block->context['postId'] );
    if ( $permalink ) {
        $more_text = '<a class="wp-block-post-excerpt__more-link" href="' . esc_url( $permalink ) . '">' . wp_kses_post( $attributes['moreText'] ) . '</a>';
    }
}
```

### 3. `packages/block-library/src/post-featured-image/index.php`

**Current:** Always wraps image in `<a>` when `isLink` is true.

**Change:** Check permalink before linking.

```php
$permalink = get_the_permalink( $post_ID );
if ( $is_link && $permalink ) {
    // ... existing link code with esc_url( $permalink ) ...
} else {
    $featured_image = $featured_image . $overlay_markup;
}
```

### 4. `packages/block-library/src/post-date/index.php`

**Current:** Always wraps date in `<a>` when `isLink` is true.

**Change:** Check permalink before linking.

```php
if ( isset( $attributes['isLink'] ) && $attributes['isLink'] && isset( $block->context['postId'] ) ) {
    $permalink = get_the_permalink( $block->context['postId'] );
    if ( $permalink ) {
        $time_tag = sprintf( '<a href="%1s">%2s</a>', esc_url( $permalink ), $time_tag );
    }
}
```

### 5. `packages/block-library/src/read-more/index.php`

**Current:** Always renders a link to the post.

**Change:** Return empty string if no permalink (block has no purpose without single view).

```php
function render_block_core_read_more( $attributes, $content, $block ) {
    if ( ! isset( $block->context['postId'] ) ) {
        return '';
    }

    $post_ID   = $block->context['postId'];
    $permalink = get_the_permalink( $post_ID );

    // Return empty if the post type has no single view.
    if ( ! $permalink ) {
        return '';
    }

    // ... rest of existing code, using $permalink instead of get_the_permalink() ...
}
```

### 6. `packages/block-library/src/latest-posts/index.php`

**Current:** Always links post titles.

**Change:** Render as `<span>` if no permalink.

```php
$post_link = get_permalink( $post );

// For featured image link:
if ( $attributes['addLinkToFeaturedImage'] && $post_link ) {
    // ... link code ...
}

// For title:
if ( $post_link ) {
    $list_items_markup .= sprintf(
        '<a class="wp-block-latest-posts__post-title" href="%1$s">%2$s</a>',
        esc_url( $post_link ),
        $title
    );
} else {
    $list_items_markup .= sprintf(
        '<span class="wp-block-latest-posts__post-title">%s</span>',
        $title
    );
}
```

### 7. `packages/block-library/src/breadcrumbs/index.php`

**Current:** Always includes `url` key in breadcrumb items.

**Change:** Only include `url` if permalink exists.

```php
foreach ( $ancestors as $ancestor_id ) {
    $permalink = get_permalink( $ancestor_id );
    $item = array(
        'label'      => block_core_breadcrumbs_get_post_title( $ancestor_id ),
        'allow_html' => true,
    );
    if ( $permalink ) {
        $item['url'] = $permalink;
    }
    $breadcrumb_items[] = $item;
}
```

Also update the paged post breadcrumb similarly.

## Optional: Editor UI Changes

Consider hiding "Link to post" toggle in block inspector when the post type has `has_single => false`. This would require:

1. Exposing `has_single` in the REST API response for post types
2. Updating block edit components to check this value
3. Conditionally rendering the link toggle

This could be a follow-up PR.

## Testing

1. Register a test post type with `has_single => false`:
```php
register_post_type( 'no_single', array(
    'label'       => 'No Single',
    'public'      => true,
    'has_archive' => true,
    'has_single'  => false,
    'show_in_rest' => true,
) );
```

2. Create posts of this type
3. Use Query Loop block to display them
4. Verify:
   - Post Title block renders without link (or with non-functional link toggle)
   - Post Excerpt "Read more" link doesn't appear
   - Post Featured Image doesn't link
   - Post Date doesn't link
   - Read More block returns empty
   - Latest Posts shows title without link
   - Breadcrumbs don't link to posts without singles

## Notes

- These changes are backwards compatible - `get_permalink()` returns a URL for all existing post types
- The `has_single` property defaults to `true`
- Post types with `has_single => false` are still publicly queryable and work in REST API
