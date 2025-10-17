query-table:: false
#+BEGIN_QUERY
{:title "当前页面的所有待办"
 :query [:find (pull ?b [*])
         :in $ ?current-page
         :where
         [?p :block/name ?current-page]
         [?b :block/page ?p] 
         (task ?b #{"NOW" "LATER" "TODO" "DOING"})]
 :inputs [:current-page]}
#+END_QUERY

- NOW 没办
  :LOGBOOK:
  CLOCK: [2025-10-17 Fri 17:46:15]
  :END:
-