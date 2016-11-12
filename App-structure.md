## Entities:
- ReadItem - single item, that represents information, that user wants to read/view/learn/etc
- ReadItemList - collection of ReadItems, that are groupped. User can set a name of it and link ReadItems to it.
- ReadItemType - type of ReadItem, created by user. Examples: article, video, website. User can select icon for it. Сan be exclusive for some ReadItemList or can be global.
- ReadItemTag - #tag, just like in Instagram. Сan be exclusive for some ReadItemList or can be global.

## Pages:
- "Dashboard":
    - Component "Read today"
    - Amount of ReadItemLists
    - Amount of ReadItems
    - Amount of ReadItemTypes
    - Amount of ReadItemTags
- "All items":
    - Component "ReadItems" with all ReadItems, ReadItemTypes, ReadItemTags
- "Lists"
    - Component "ReadItemLists"
    - "Lists/:id"
        - Component "ReadItems" with ReadItemList's ReadItems, ReadItemTypes, ReadItemTags
- "Types"
    - Component "ReadItemTypes"
- "Tags"
    - Component "ReadItemTags"


## Components:

- "Read today" - 3 random ReadItem with the highest priority
    - @Input() Array<ReadItem>
    - It has its own service-singleton, which keeps a list of 3 ReadItem in localStorage and each new day reveals new 3 ReadItem. This is to due to prevent 3 ReadItem to update themselves on page reload.
    - Has the Refresh button to get the other three ReadItems
    - Each ReadItem has a Refresh button to get its place another ReadItem

- "ReadItems" - ReadItems, that are grouped by priority (optional)
    - @Input() Array <ReadItem>
    - @Input() Array <ReadItemType>
    - @Input() Array <ReadItemTag>
    - Has search
    - Has filter
        - Search by name
        - Search by url
        - Filter by type
        - Filter by keyword
        - Priority filter
        - Viewed
    - Has grouping (can be disabled)
    - Has sorting (by name, by reference, by type, by priority)
    - It can be displayed both on the Dashboard page and on page ReadItemList-a
    - Inner components:
        - "Search"
        - "ReadItem" - TODO
            - TODO
- "ReadItemLists" - TODO
    - TODO
- "ReadItemList" - TODO
    - TODO
- "ReadItemTags" - TODO
    - TODO
- "ReadItemTypes" - TODO
    - TODO
- "Search" - TODO
    - TODO
- "Filter" - TODO
    - TODO