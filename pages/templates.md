query-table:: false
#+BEGIN_QUERY
{:title "当前页面的所有待办"
 :query [:find (pull ?b [*])
         :in $ ?current-page
         :where
         [?p :block/name ?current-page]
         [?b :block/page ?p]  ; 关键修正：使用 :block/page 而非 :block/refs
         (task ?b #{"NOW" "LATER" "TODO" "DOING"})]
 :inputs [:current-page]}
#+END_QUERY

- LATER 没办
-