# Hook Patterns

Aegis provides a dynamic content injection system using WordPress hooks. This system allows developers and the companion plugin to insert content at specific locations throughout templates without modifying template files directly.

## Understanding Hook Patterns

Hook patterns use the WordPress action and filter hook system to inject block content at predefined locations in the theme. This approach:

- Keeps template files clean and maintainable.
- Allows plugins to add content without template overrides.
- Enables site-specific customizations without modifying theme files.
- Supports conditional content injection based on context.

## How It Works

1. **Theme defines hook locations** — Specific positions in templates where content can be injected.
2. **Plugins or custom code register callbacks** — Functions attached to those hooks return or output block markup.
3. **Content renders at runtime** — When the template renders, hooks fire and inject the registered content.

## Available Hook Locations

### Global Hooks

These hooks fire on every page:

| Hook | Location | Description |
|------|----------|-------------|
| `aegis_before_header` | Before the header template part | Content above the header |
| `aegis_after_header` | After the header template part | Content below the header |
| `aegis_before_footer` | Before the footer template part | Content above the footer |
| `aegis_after_footer` | After the footer template part | Content below the footer |
| `aegis_before_content` | Before the main content area | Opening of main section |
| `aegis_after_content` | After the main content area | Closing of main section |

### Single Post/Page Hooks

These hooks fire on single posts and pages:

| Hook | Location | Description |
|------|----------|-------------|
| `aegis_before_post_title` | Before the post title | Content above the title |
| `aegis_after_post_title` | After the post title | Content below the title (metadata area) |
| `aegis_before_post_content` | Before the post content | Content above the body |
| `aegis_after_post_content` | After the post content | Content below the body |
| `aegis_before_comments` | Before the comments section | Content above comments |
| `aegis_after_comments` | After the comments section | Content below comments |

### Archive Hooks

These hooks fire on archive pages (blog, category, tag, author):

| Hook | Location | Description |
|------|----------|-------------|
| `aegis_before_archive_title` | Before the archive header | Content above the archive title |
| `aegis_after_archive_title` | After the archive header | Content below the archive description |
| `aegis_before_loop` | Before the post loop | Content above the post list |
| `aegis_after_loop` | After the post loop | Content below the post list |
| `aegis_between_posts` | Between loop iterations | Content between individual posts |

### WooCommerce Hooks

When WooCommerce is active, additional hooks are available:

| Hook | Location | Description |
|------|----------|-------------|
| `aegis_before_product_loop` | Before the product grid | Content above products |
| `aegis_after_product_loop` | After the product grid | Content below products |
| `aegis_before_cart_totals` | Before cart totals | Content above the order summary |
| `aegis_before_checkout_form` | Before checkout fields | Content above the form |

## Registering Content to Hooks

### Basic Usage

```php
add_action( 'aegis_after_post_content', function() {
    echo '<!-- wp:paragraph --><p>Thank you for reading!</p><!-- /wp:paragraph -->';
} );
```

### With Priority and Context

```php
add_action( 'aegis_before_header', 'aegis_announcement_banner', 10 );

function aegis_announcement_banner() {
    // Only show on the front page
    if ( ! is_front_page() ) {
        return;
    }
    
    echo '<!-- wp:group {"className":"announcement-banner"} -->';
    echo '<div class="wp-block-group announcement-banner">';
    echo '<!-- wp:paragraph --><p>Free shipping on orders over $50!</p><!-- /wp:paragraph -->';
    echo '</div>';
    echo '<!-- /wp:group -->';
}
```

### Injecting Block Patterns

```php
add_action( 'aegis_after_content', function() {
    if ( is_single() ) {
        // Render a registered block pattern
        $pattern = do_blocks( '<!-- wp:pattern {"slug":"aegis/newsletter-simple"} /-->' );
        echo $pattern;
    }
} );
```

## Hook Priority

Hooks support priority ordering for multiple injections at the same location:

| Priority | Execution Order |
|----------|----------------|
| 1–9 | Runs first (early) |
| 10 | Default priority |
| 11–20 | Runs after default |
| 99+ | Runs last |

Multiple functions attached to the same hook execute in priority order:

```php
add_action( 'aegis_after_header', 'breadcrumbs_output', 5 );      // Runs first
add_action( 'aegis_after_header', 'notification_banner', 10 );    // Runs second
add_action( 'aegis_after_header', 'secondary_nav', 20 );          // Runs third
```

## Conditional Injection

Combine hooks with WordPress conditional tags for context-aware content:

```php
add_action( 'aegis_before_content', function() {
    if ( is_category( 'news' ) ) {
        echo '<!-- wp:paragraph --><p>Latest news articles:</p><!-- /wp:paragraph -->';
    }
} );
```

### Common Conditional Tags

| Tag | Context |
|-----|---------|
| `is_front_page()` | Homepage |
| `is_single()` | Single posts |
| `is_page()` | Static pages |
| `is_archive()` | Archive pages |
| `is_category( $slug )` | Specific category |
| `is_user_logged_in()` | Authenticated visitors |
| `is_cart()` | WooCommerce cart page |
| `is_checkout()` | WooCommerce checkout page |

## Aegis Plugin Hooks

The free Aegis Plugin uses the hook system to inject its features:

- Map blocks can be injected at specific template locations.
- Modal triggers can be attached to hook points.
- Additional dynamic content from plugin settings.

## Best Practices

- **Use specific hooks** — Attach to the most specific hook available rather than broad global hooks.
- **Check context** — Always use conditional tags to ensure content appears only where intended.
- **Use block markup** — Inject content as block markup for proper rendering and styling.
- **Set priorities** — Use priorities to control the order of multiple injections.
- **Keep it clean** — Remove hooks when they are no longer needed (use `remove_action()`).

## Removing Default Hook Content

To remove content injected by Aegis or its plugins:

```php
remove_action( 'aegis_after_post_content', 'aegis_default_related_posts', 10 );
```

Ensure you match both the function name and priority when removing hooks.

## Next Steps

- [[conditional-logic]] — Block-level visibility without code.
- [[hooks-and-filters]] — Complete hook and filter reference.
- [[architecture]] — How hooks fit into the theme architecture.
- [[contributing]] — Contributing hooks and features.
