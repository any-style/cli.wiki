Try to write smarter queries, so a rule would just fail right on matched nodes.
This will make rule cleaner and more performant.
Here query matches array creation that contains array element
followed by `,` and also immediately followed by `]` or `)`.
```typescript
run((ctx) => {
    const matches = ctx.query('php', `
        (
            array_creation_expression
            (array_element_initializer)
            "," @trailing-comma
            .
            (comment)?
            .
            [
                "]"
                ")"
            ]
        )
    `)

    for (const match of matches) {
        for (const capture of match.captures) {
            ctx
                .violation('Trailing comma in array declaration.')
                .setRange(capture.node.startIndex, capture.node.endIndex)
        }
    }

    // For loops from above can be expressed like so.
    ctx.toViolations('Trailing comma in array declaration.', matches)
})
```

In contrast, a naive approach would be by using simpler query and do more logic in rule.
Here any array creation is matched and node children are iterated backwards. If `,` is
encountered before element creation, then rule failure is located.
```typescript
run((ctx) => {
    const matches = ctx.query('php', `
        (array_creation_expression) @array
    `)

    for (const match of matches) {
        for (const capture of match.captures) {
            let ctn = capture.node.childCount
            let seen_element = false
            while (ctn) {
                const child_node = capture.node.children[-- ctn]
                if (child_node.type === 'array_element_initializer') {
                    break;
                } else if (child_node.type === ',') {
                    ctx
                        .violation('Trailing comma in array declaration.')
                        .setRange(capture.node.startIndex, capture.node.endIndex)
                }
            }
        }
    }
})
```
