# WP Arabic Virtual Keyboard

Add an Arabic keyboard to a WordPress page with one shortcode. Visitors can write **مرحبًا بالعالم** using a mouse or touchscreen, even if their device has no Arabic keyboard layout.

[![WordPress.org version](https://img.shields.io/wordpress/plugin/v/wp-arabic-virtual-keyboard?label=WordPress.org&style=flat-square)](https://wordpress.org/plugins/wp-arabic-virtual-keyboard/)
[![Total downloads](https://img.shields.io/wordpress/plugin/dt/wp-arabic-virtual-keyboard?style=flat-square)](https://wordpress.org/plugins/wp-arabic-virtual-keyboard/advanced/)
[![License](https://img.shields.io/github/license/WebExplorar/WP-Arabic-Virtual-Keyboard?style=flat-square)](LICENSE)
[![Open issues](https://img.shields.io/github/issues-raw/WebExplorar/WP-Arabic-Virtual-Keyboard?style=flat-square)](https://github.com/WebExplorar/WP-Arabic-Virtual-Keyboard/issues)

**[Get the plugin on WordPress.org](https://wordpress.org/plugins/wp-arabic-virtual-keyboard/)** · [Support](https://wordpress.org/support/plugin/wp-arabic-virtual-keyboard/) · [Release history](https://wordpress.org/plugins/wp-arabic-virtual-keyboard/#developers)

> [!IMPORTANT]
> This repository contains the original **v2.0** implementation. For a live site, install the maintained release from WordPress.org. The version and download badges above refer to that listing.

## Add the keyboard to a page

1. In your WordPress dashboard, go to **Plugins → Add Plugin**, search for **WP Arabic Virtual Keyboard** by Sumith Harshan, then install and activate it.
2. Open a post or page, add a **Shortcode** block and paste the following line.

```text
[wp-arabic-virtual-keyboard]
```

3. Preview the page. Select the keys below in order to type the Arabic greeting **سلام**.

| First | Second | Third | Result |
| :---: | :---: | :---: | :---: |
| س | لا | م | سلام |

The middle key inserts two letters, **ل** and **ا**, in one click.

## تجربة الكتابة بالعربية

أضف الرمز القصير في محرر ووردبريس، ثم افتح معاينة الصفحة. اضغط على مفتاح **س** ثم **لا** ثم **م** لكتابة كلمة **سلام**. يمكنك إضافة الحركات ونسخ النص بعد الانتهاء.

## Keyboard preview

![Original keyboard with a right-to-left text area, Arabic letters, numerals and vowel marks](screenshot-1.png)

*The original v2.0 layout. The current WordPress.org release adapts to narrow screens.*

## What visitors can do

- Type Arabic letters and numerals such as **١٢٣** in a right-to-left text area.
- Add vowel marks, shadda and sukun. For example, add a fatha to **ب** to write **بَ**.
- Edit text at the cursor, select it and copy it into another app.
- Choose **Search Google** to open a search in a new tab. Typing happens in the browser. Only the search action sends the query to Google.

## Which version should I use?

| | WordPress.org release | This GitHub repository |
| --- | --- | --- |
| Version | [4.2.0](https://plugins.svn.wordpress.org/wp-arabic-virtual-keyboard/tags/4.2.0/) | [2.0](index.php) |
| Layout | Responsive, with independent keyboards on one page | Fixed width, designed for one keyboard |
| Copy | Browser clipboard with a fallback | Legacy Flash-based control |
| WordPress testing | Tested up to 7.2 | [Original notes](readme.txt) list 4.1.1 |

If the browser blocks clipboard access, choose **Select all** and use your device’s Copy command. The original Flash control in this repository is obsolete.

<details>
<summary>Explore the original source</summary>

| File | Purpose |
| --- | --- |
| [index.php](index.php) | Registers the shortcode and renders the text area and keys. |
| [js/script.js](js/script.js) | Handles character insertion, cursor movement, deletion and search. |
| [css/style.css](css/style.css) | Styles the keyboard rows, key labels and text area. |
| [admin.php](admin.php) | Displays setup instructions in the dashboard. |

</details>

Created by [Sumith Harshan](https://github.com/sumithharshan) · [License](LICENSE)
