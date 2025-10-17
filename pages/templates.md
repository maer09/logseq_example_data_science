template:: 查询本页待办
query-table:: false
#+BEGIN_QUERY
{:title "🚩待办"
:query [:find (pull ?b [*])
 :where
 [?b :block/marker ?marker]
 [(contains? #{"TODO" "LATER" "NOW" "DOING"} ?marker)]
 [?b :block/page ?p]
 [?p :block/name ?current-page]
:inputs [:current-page]
]}
#+END_QUERY
template:: 查询本页待办
query-table:: false

- LATER 没办