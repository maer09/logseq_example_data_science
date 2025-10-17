query-table:: false
template:: 查询本页待办
#+BEGIN_QUERY
{:title "🚩待办"
:query [:find (pull ?b [*])
 :where
 [?b :block/marker ?marker]
 [(contains? #{"TODO" "LATER" "NOW" "DOING"} ?marker)]
 [?b :block/page ?p]
 [?p :block/name ?current-page]
]}
#+END_QUERY

- LATER 没办
- {{query (and (page :current-page) (or (todo TODO) (todo DOING) (todo NOW) (todo LATER)))}}
-