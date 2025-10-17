query-table:: false
#+BEGIN_QUERY
{:title "当前页面的所有待办"
:query [:find (pull ?b [*])
:in $ ?current-page
:where
[?p :block/name ?current-page]
[?b :block/refs ?p]
(task ?b #{"NOW" "LATER" "TODO" "DOING"})]
:inputs [:current-page]}
#+END_QUERY

- LATER 没办
- {{query (and (page :current-page) (or (todo TODO) (todo DOING) (todo NOW) (todo LATER)))}}
-