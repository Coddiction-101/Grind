# Today, I dived deep into _CSS Selectors_

### 1. Selector Fundamentals
- What are CSS selectors?
- How CSS selectors target HTML elements
- CSS selector syntax and structure
- Selector names and symbols
- Connecting CSS selectors with HTML elements
- Difference between selectors and CSS properties
- Understanding selector matching
- Multiple selectors in a single stylesheet

### 2. Basic Selectors
- Element selector – Selecting elements using tag names
- Class selector (`.`) – Selecting elements using class names
- ID selector (`#`) – Selecting elements using unique IDs
- Universal selector (`*`) – Selecting all HTML elements
- Grouping selector (`,`) – Applying styles to multiple selectors
- Difference between class and ID selectors
- Using multiple classes on a single element

### 3. Pseudo-classes
- What are CSS pseudo-classes?
- Pseudo-class syntax (`:`)
- `:hover` – Selecting elements during mouse hover
- `:focus` – Selecting elements when they receive focus
- `:active` – Selecting elements during activation
- `:visited` – Selecting previously visited links
- `:link` – Selecting unvisited links
- `:first-child` – Selecting the first child element
- `:last-child` – Selecting the last child element
- `:nth-child()` – Selecting elements based on their position
- `:nth-child(odd)` and `:nth-child(even)`
- `:nth-child(2n)` and `:nth-child(2n+1)`
- Difference between `:nth-child()` and `:nth-of-type()`

### 4. Combinator Selectors
- What are CSS combinators?
- Descendant combinator (space) – Selecting nested elements
- Child combinator (`>`) – Selecting direct children
- Next-sibling combinator (`+`) – Selecting the immediately following sibling
- Subsequent-sibling combinator (`~`) – Selecting all following siblings
- Difference between descendant and child selectors
- Understanding parent, child and sibling relationships

### 5. Attribute Selectors
- What are CSS attribute selectors?
- `[attribute]` – Selecting elements with a specific attribute
- `[attribute="value"]` – Exact attribute value matching
- `[attribute~="value"]` – Matching a specific word
- `[attribute|="value"]` – Matching exact value or value followed by a hyphen
- `[attribute^="value"]` – Matching values starting with specific text
- `[attribute$="value"]` – Matching values ending with specific text
- `[attribute*="value"]` – Matching values containing specific text
- Practical use of attribute selectors in forms and links

### 6. Advanced Selector Concepts
- Selector specificity and priority
- Specificity hierarchy: ID, class, element
- Understanding specificity calculation
- Multiple selectors targeting the same element
- CSS cascade and source order
- Inheritance vs specificity
- Understanding `!important`
- Combining multiple selectors
- Selector readability and maintainability
- Common selector mistakes and debugging

### 7. Practical Exercises
- Style different HTML elements using element selectors
- Create reusable styles using class selectors
- Target specific elements using ID selectors
- Build interactive buttons using `:hover`, `:focus` and `:active`
- Create navigation link styles using link pseudo-classes
- Create alternating table rows using `:nth-child()`
- Style nested elements using combinators
- Build form styles using attribute selectors
- Combine multiple selectors to create complex styling rules
- Inspect and debug selectors using Browser DevTools
