Filtering a Collection with Pattern Matching
`iex(33)> test                                   `
`[ok: %{"a" => "one"}, error: %{"b" => "two"}]`
`iex(34)> Enum.filter(test, &match?({:ok, _},&1))`
`[ok: %{"a" => "one"}]`
`Instead of match `
    `test |> Enum.filter(fn`
      `{:ok, _value} -> true`
      `_ -> false`
    `end)`
Filter and Map and Extract nth Element of Tuple
`iex(43)> test                                                                                  `
`[ok: %{"a" => "one"}, error: %{"b" => "two"}]`
`iex(44)> test |> Enum.filter(&match?({:ok, _},&1)) |> Enum.map(&(&1 |> elem(1)))`
`[%{"a" => "one"}]`
Executing Anonymous function in a pipeline
`    data `
    `|> Enum.map(&elem(&1, 1))`
    `|> write_poi`
    `|> (fn`
          `{:ok, data} -> IO.puts("Wrote #{Enum.count(data)} records succesfully")`
          `_ -> IO.puts("Failed to write records to File")`
        `end).()`
