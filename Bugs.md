## Option looks selected but is not
An option looks selected but is actually not, leading to weird results. _e.g. In revenue redistribution, "party treasury" seems selected when loading, but the corresponding amount is not refreshed_

Solution : Just as in action_senate.twig, auto select options at the end of the page, so they are selected when loading.