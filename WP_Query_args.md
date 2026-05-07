````md
# WP_Query Comprehensive Reference

Compiled by **luetkemj**  
Source: http://luetkemj.com

- Codex: https://codex.wordpress.org/Class_Reference/WP_Query
- Core Source: https://core.trac.wordpress.org/browser/tags/3.3.1/wp-includes/query.php

---

# Basic Structure

```php
$args = array(
    // query arguments here
);

$query = new WP_Query($args);
```

---

# Author Parameters

Show posts associated with specific authors.

```php
'author'      => '1,2,3', // Include author IDs
'author_name' => 'luetkemj', // User nicename
```

Exclude authors:

```php
'author' => '-1,-2,-3'
```

---

# Category Parameters

```php
'cat'                 => 5,
'category_name'       => 'news',
'category__and'       => array(2, 6),
'category__in'        => array(2, 6),
'category__not_in'    => array(2, 6),
```

| Parameter          | Description                   |
| ------------------ | ----------------------------- |
| `cat`              | Category ID                   |
| `category_name`    | Category slug                 |
| `category__and`    | Must belong to ALL categories |
| `category__in`     | Belong to ANY categories      |
| `category__not_in` | Exclude categories            |

---

# Tag Parameters

```php
'tag'             => 'cooking',
'tag_id'          => 5,
'tag__and'        => array(2, 6),
'tag__in'         => array(2, 6),
'tag__not_in'     => array(2, 6),
'tag_slug__and'   => array('red', 'blue'),
'tag_slug__in'    => array('red', 'blue'),
```

---

# Taxonomy Parameters

`tax_query` allows complex taxonomy queries.

```php
'tax_query' => array(
    'relation' => 'AND',

    array(
        'taxonomy'         => 'color',
        'field'            => 'slug',
        'terms'            => array('red', 'blue'),
        'include_children' => true,
        'operator'         => 'IN',
    ),

    array(
        'taxonomy'         => 'actor',
        'field'            => 'id',
        'terms'            => array(103, 115, 206),
        'include_children' => false,
        'operator'         => 'NOT IN',
    ),
),
```

## Operators

- `IN`
- `NOT IN`
- `AND`

---

# Post & Page Parameters

```php
'p'               => 1,
'name'            => 'hello-world',
'page_id'         => 10,
'pagename'        => 'about-us',
'post_parent'     => 1,
'post__in'        => array(1,2,3),
'post__not_in'    => array(4,5,6),
```

> You cannot use `post__in` and `post__not_in` together.

---

# Post Type & Status Parameters

## Post Types

```php
'post_type' => array(
    'post',
    'page',
    'attachment',
    'revision',
    'my-custom-post-type',
),
```

Or:

```php
'post_type' => 'any',
```

---

## Post Status

```php
'post_status' => array(
    'publish',
    'pending',
    'draft',
    'future',
    'private',
    'inherit',
    'trash',
),
```

Or:

```php
'post_status' => 'any',
```

---

# Pagination Parameters

```php
'posts_per_page'         => 10,
'posts_per_archive_page' => 10,
'nopaging'               => false,
'paged'                  => get_query_var('paged'),
```

## Show All Posts

```php
'posts_per_page' => -1
```

---

# Offset Parameter

```php
'offset' => 3,
```

Skip first 3 posts.

---

# Order & Orderby Parameters

```php
'order'   => 'DESC',
'orderby' => 'date',
```

## Order Values

- `ASC`
- `DESC`

---

## Orderby Values

```php
'orderby' => 'ID'
'orderby' => 'author'
'orderby' => 'title'
'orderby' => 'date'
'orderby' => 'modified'
'orderby' => 'parent'
'orderby' => 'rand'
'orderby' => 'comment_count'
'orderby' => 'menu_order'
'orderby' => 'meta_value'
'orderby' => 'meta_value_num'
'orderby' => 'post__in'
```

---

# Sticky Post Parameters

```php
'ignore_sticky_posts' => true,
```

---

# Date & Time Parameters

```php
'year'     => 2025,
'monthnum' => 5,
'w'        => 25,
'day'      => 17,
'hour'     => 13,
'minute'   => 30,
'second'   => 15,
```

---

# Custom Field Parameters

## Basic Meta Query

```php
'meta_key'     => 'price',
'meta_value'   => '100',
'meta_compare' => '>=',
```

---

## Advanced Meta Query

```php
'meta_query' => array(

    array(
        'key'     => 'color',
        'value'   => 'blue',
        'type'    => 'CHAR',
        'compare' => '=',
    ),

    array(
        'key'     => 'price',
        'value'   => array(10, 100),
        'type'    => 'NUMERIC',
        'compare' => 'BETWEEN',
    ),

),
```

---

## Compare Operators

- `=`
- `!=`
- `>`
- `>=`
- `<`
- `<=`
- `LIKE`
- `NOT LIKE`
- `IN`
- `NOT IN`
- `BETWEEN`
- `NOT BETWEEN`

---

# Permission Parameters

```php
'perm' => 'readable',
```

Possible values:

- `readable`
- `editable`

---

# Cache Parameters

```php
'no_found_rows'          => false,
'cache_results'          => true,
'update_post_term_cache' => true,
'update_post_meta_cache' => true,
```

## Performance Tip

Use:

```php
'no_found_rows' => true
```

when pagination is NOT needed.

---

# Search Parameters

```php
's'        => 'wordpress',
'exact'    => true,
'sentence' => true,
```

| Parameter  | Description       |
| ---------- | ----------------- |
| `s`        | Search keyword    |
| `exact`    | Match exact words |
| `sentence` | Phrase search     |

---

# Full Example

```php
$args = array(
    'post_type'      => 'post',
    'posts_per_page' => 10,
    'category_name'  => 'news',
    'orderby'        => 'date',
    'order'          => 'DESC',
);

$query = new WP_Query($args);

if ($query->have_posts()) :

    while ($query->have_posts()) :
        $query->the_post();

        the_title();

    endwhile;

endif;

wp_reset_postdata();
```

---

# Performance Best Practices

## Faster Queries

```php
'no_found_rows' => true
```

Use when pagination is unnecessary.

---

## Disable Cache (rare cases)

```php
'cache_results' => false
```

Usually NOT recommended.

---

# Common Real-World Examples

---

## Latest 5 Posts

```php
$args = array(
    'posts_per_page' => 5,
);
```

---

## Posts from Multiple Categories

```php
$args = array(
    'category__in' => array(2, 5, 8),
);
```

---

## Custom Post Type Query

```php
$args = array(
    'post_type' => 'product',
);
```

---

## WooCommerce Products Under $100

```php
$args = array(
    'post_type' => 'product',

    'meta_query' => array(
        array(
            'key'     => '_price',
            'value'   => 100,
            'compare' => '<=',
            'type'    => 'NUMERIC',
        ),
    ),
);
```

---

## Random Posts

```php
$args = array(
    'orderby' => 'rand',
);
```

---

# Loop Structure

```php
$query = new WP_Query($args);

if ($query->have_posts()) :

    while ($query->have_posts()) :
        $query->the_post();

        // Content here

    endwhile;

endif;

wp_reset_postdata();
```

---

# Important Notes

- Always call `wp_reset_postdata()`
- Use `meta_query` for advanced custom field filtering
- Use `tax_query` for custom taxonomy filtering
- Avoid unnecessary queries inside loops
- Prefer pagination over `posts_per_page => -1`

---

# Useful References

- https://developer.wordpress.org/reference/classes/wp_query/
- https://developer.wordpress.org/reference/classes/wp_meta_query/
- https://developer.wordpress.org/reference/classes/wp_tax_query/
````
