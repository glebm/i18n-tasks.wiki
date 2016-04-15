# Create a new tree branch

Running this command:

```bash
echo 'en.my.new.tree' | i18n-tasks tree-convert -f keys -t yaml | i18n-tasks tree-set-value Hello | i18n-tasks data-merge
```

This will add this tree to your yaml file:

```yml
en:
  my:
    new:
      tree: Hello
```

# Move keys from one branch to another

Move all elements from tree `articles.filters.*` to `articles.filter_data.*`

```bash
i18n-tasks data -f yaml | i18n-tasks tree-filter articles.filters.* | i18n-tasks tree-rename-key *.filters filter_data | i18n-tasks data-merge
i18n-tasks data -f yaml | i18n-tasks tree-filter articles.filters.* | i18n-tasks data-remove
```

Input:

```yml
articles:
  filters:
    key1: Key1
    key2: Key2
    key3:
      key4: key4
```

Output:

```yml
articles:
  filter_data:
    key1: Key1
    key2: Key2
    key3:
      key4: key4
```
