## Contents

<!-- TOC -->

1. [Introduction](#introduction)
1. [Modular content in Rich text](#modular-content-in-rich-text)
1. [Implementing a resolver](#implementing-a-resolver)
1. [Retrieving Rich text content](#retrieving-rich-text-content)

<!-- /TOC -->

## Introduction

This page describes how to resolve inline modular content items in Rich text fields.

## Modular content in Rich text

[Rich text elements](http://help.kenticocloud.com/authoring-experience-and-collaboration/creating-content/authoring-content-in-the-rich-text-editor#adding-modular-content) in Kentico Cloud can contain other content items included as content modules. For example, if you write a blog post, you might want to insert a video or testimonial to a specific place in your article.

Without adjusting your application, any content module in a Rich text element will resolve to an empty object reference, which won't be rendered on the page.

```html
<object type="application/kenticocloud" data-type="item" data-codename="donate_with_us"></object>
```

To display the content module in the rich text on your website, you need to define exactly how it should be rendered:

1. [Implement](#implementing-a-resolver) a inline modular content resolver
2. [Register](#registering-a-resolver) the resolver within the `DeliveryClient` instance
3. [Retrieve](#retrieving-rich-text-content) content of a Rich text element

For example, let's say you want to add YouTube videos to your article. In such case, you would need a content type *YouTube video* with a single Text element for the *Video ID*.

## Implementing a resolver

Your resolver must implement the `InlineModularContentResolverInterface` interface, which defines the `resolveInlineModularContent()` method for resolving modular content items to HTML markup.

**Note**: We recommend to return a valid HTML5 fragment.

```php
class CustomModularContentResolver implements InlineModularContentResolverInterface
{
    public function resolveInlineModularContent($input, $item)
    {
        if(empty($item)){
            return $input; 
        }

        switch ($item->system->type) {
            case 'youtube_video':
                return "<div><iframe type=\"text/html\" width=\"640\" height=\"385\" style=\"display:block; margin: auto; margin-top:30px ; margin-bottom: 30px\" src=\"https://www.youtube.com/embed/".$item->elements->video_id->value."?autoplay=1\" frameborder=\"0\"></iframe></div>";
        }

        return $input;
    }
}
```

If the resolver or the content item itself is not available, the object reference remains in html.

When are content items available?

* For live environment, a content item is available when published, and unavailable when deleted or unpublished.
* For preview environment, a content item is available when it exists in the project inventory, and unavailable when deleted.

## Registering a resolver

Once you implement the resolver, you need to register it in the `DeliveryClient`.

```php
// Sets the resolver as an optional dependency of the DeliveryClient
$client = new DeliveryClient("975bf280-fd91-488c-994c-2f04416e5ee3");
$client->inlineModularContentResolver = new CustomModularContentResolver();  
```

### Custom default resolver

If you need to customize the application behavior for cases when no resolution for type exists, you need to extend the `resolveInlineModularContent` method by the default statement.

```php
// Sample resolver implementation
class CustomModularContentResolver  implements InlineModularContentResolverInterface
{
    public function resolveInlineModularContent($input, $item)
    {
        if(empty($item)){
            return $input; 
        }

        switch ($item->system->type) {
            case 'youtube_video':
                return "<div><iframe type=\"text/html\" width=\"640\" height=\"385\" style=\"display:block; margin: auto; margin-top:30px ; margin-bottom: 30px\" src=\"https://www.youtube.com/embed/".$item->elements->video_id->value."?autoplay=1\" frameborder=\"0\"></iframe></div>";
            default:
                return "<div>Content not available.</div>";
        }
    }
}
```

## Retrieving Rich text content

Now, when you retrieve content of a Rich text element via a property, content modules based on the *Youtube video* will be resolved correctly.

```php
// Retrieves the 'Coffee beverages explained' article
 $item = $client->getItem('coffee_beverages_explained');

// Retrieves text from the 'body_copy' Rich text element
$description = $item->bodyCopy;
```

The HTML output of your content item resolver is now included in the Rich text.

```html
<div><iframe type=\"text/html\" width=\"640\" height=\"385\" style=\"display:block; margin: auto; margin-top:30px ; margin-bottom: 30px\" src=\"https://www.youtube.com/embed/wZZ7oFKsKzY?autoplay=1\" frameborder=\"0\"></iframe></div>
```

![Analytics](https://kentico-ga-beacon.azurewebsites.net/api/UA-69014260-4/Kentico/delivery-sdk-php/wiki/Modular-content-items-resolving-in-Rich-text?pixel)