# Snippets to Write Up:

### UpDwn Hack
(http://updwn.co/)

```
var myTitle = 'Jen Page (all rooms named Jen Page)';
var id = '-KAKt5llsPClHGzbQAtG';
function changeIt() {
  if ($('.edit[data-id=' + id).data('title') !== myTitle) {
    optionsRef.child(id + '/title').set('myTitle');
  }
  window.setTimeout(changeIt, 1);
}
```

Source: Jen Page


### Extract and pretty print stack trace from logback logs

```
cat tmp | jq ".stack_trace" | xargs printf
```
