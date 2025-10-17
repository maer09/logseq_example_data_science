query-table:: false
template:: 本页待办
#+BEGIN_QUERY
{:title ""本页待办""
 :query [:find (pull ?b [*])
         :in $ ?current-page
         :where
         [?p :block/name ?current-page]
         [?b :block/page ?p] 
         (task ?b #{"NOW" "LATER" "TODO" "DOING"})]
 :inputs [:current-page]}
#+END_QUERY

- 查询所有含有
  :LOGBOOK:
  CLOCK: [2025-10-17 Fri 17:46:15]
  :END: