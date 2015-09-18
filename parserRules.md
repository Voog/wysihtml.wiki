# parserRules

Object which includes parser rules to apply for html for code cleanup.

**Basic structure of parser configuration object:**

    {
    	classes: {}, // Classes white-list
    	classes_blacklist: {}, // black-list of classes. Available if classes is set to "any"
    	type_definitions: {}, // Type definitions for "one_of_type" declarations in tags
    	comments: true, // Allows html comments to be kept
    	tags: {}, defines white-list of allowed tagNames with additional restrictions and options
    }

## classes

Object defining white-list of allowed classnames. Classnames are given as object keys and their values must be truthy (`1` / `true`). All classes that are not in this list are removed.

    "classes": {
        "wysiwyg-color-aqua": 1,
        "wysiwyg-color-black": 1,
        "wysiwyg-color-blue": 1
     }

To pass all classes as allowed or use `classes_blacklist` instead define `classes` as `"any"`.

    "classes": "any"
 
## classes_blacklist

Object defining black-list of classes (classes the will be removed if found). Available if `classes` is set to `"any"`. Example:

    "classes_blacklist": {
        "Apple-interchange-newline": 1,
        "MsoNormal": 1,
        "MsoPlainText": 1
    }

## type_definitions

## comments

## tags

Tag white-list of allowed tag names. Allowed tag names are given as object keys and their values just be objects:

    tags: {
        strong: {},
        b:      {},
        i:      {}
     } 

# pasteParserRulesets