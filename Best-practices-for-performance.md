We can get a lot of quick wins performance wise in our code-base by following the rules on https://springrts.com/wiki/Lua_Performance. Please refer to this document when reading the suggestions below

_**[TEST 1][t1]**_
This is about localizing references. By default everything is reached from the global scope and often from a table. Example:
```lua
-- slow, avoid
math.min()

-- top of the file
local min = math.min

-- somewhere in your code
min(a, b)
```

_**[TEST 4][t4]**_
This refers to the lua function `math.max`. Accepts the highest value of 2. It's faster to manually check which is higher and assign that, compared to the function call. It doesn't matter for code that's ran everyone once in a while, but if it's performance critical code (hot path, often executed), it's wise to apply this optimization.

_**[TEST 8][t8]**_
This test is to show that function definitions inside a loop, or scope, executed many times, costs a lot of overhead. Whenever possible, move your function definition someplace where defining it is only done once.
```lua
-- slow
local function test()
    local testf = function () end
    -- or even
    for i = 1, 100 do
        (function())
    end
end

-- instead do
local testf = function () end

local function test()
    for i = 1, 100 do
        testf()
    end
end
```

_**[TEST 9][t9]**_
This is test is really important for sequential tables (so starting at 1 and always adding 1 to the index). When iterating over the table, calling pairs or ipairs is really slow compared to keeping track of the table size and accessing it +1 when iterating. This only works if the table is sequential!
```lua
-- slow
for j,v in ipairs(a) do
  x=v
end

-- fast
for i=1,#a do
  x=a[i]
end
```

_**[TEST 11][t11]**_
This is a generic solution for pretty much anything. Whenever you have to access a certain key multiple times, reference it in a local. In case of tabels, it's always a reference, changing the reference, changes the original as well, it's not a copy.
```lua
local create_entity = game.surfaces.nauvis.create_entity

for i = 1, 100 do
    create_entity(...)
end

-- and
local my_table = {
    some_other_table = {
        counter = 0,
    }
}

-- slow
my_table.some_other_table.counter = my_table.some_other_table.counter  + 1
my_table.some_other_table.counter = my_table.some_other_table.counter  + 1

-- faster
local some_other_table = my_table.some_other_table
local counter = some_other_table.counter
counter = counter + 1
counter = counter + 1
some_other_table.counter = counter
```

_**[TEST 12: table insert][t12.1]**_
When inserting items into a table, it's common to use `table.insert`, but this is extremely slow. If you're in a loop, keep a counter and directly set it with: `my_table[current_counter]`. If you want to append an item to a table without a loop, use: `my_table[#my_table + 1]`

Note: In redmew's testing, the assertion about creating tables using the counter `my_table[current_counter]` was confirmed. When appending, using `my_table[#my_table + 1]` showed no benefit over `table.insert`

_**[TEST 12: table create][t12.2]**_
When creating a table, lua does some smart memory allocating as it knows ahead of time what the size should be. It's wise to avoid using custom indexes, but it's also important to combine the creation of the array and setting the values. If you know ahead of time what the size will be and this is static, reserve some slots.
```lua
-- slow
local my_table = {}
my_table[1] = 'foo'
my_table[2] = 'bar'
my_table[3] = 'baz'

-- faster
local my_table = {true, true, true}
my_table[1] = 'foo'
my_table[2] = 'bar'
my_table[3] = 'baz'

-- fastest
local my_table = {'foo', 'bar', 'baz'}
```

_**[TEST 13][t13]**_
Lua doesn't do well with static analyzation. Whenever it sees a table structure, it will create and insert that table structure. Meaning if you have a table definition inside a loop or function callback, it will create, initialize, and store this table in memory every single iteration. This also triggers heavy garbage collection. Note that this is only useful for static code, something that is not altered, like a color definition in factorio: `{r = 255, g = 200, b = 100}`. A side-effect of this is that the table is never copied, it's always a reference, so make sure it's not modified.

```lua
-- slow
local my_table = {}
for i = 1, 100 do
    my_table[i] = {r = 255, g = 200, b = 100} -- created and stored in memory, then garbage collected
end

-- fast
local my_table = {}
local color = {r = 255, g = 200, b = 100}
for i = 1, 100 do
    my_table[i] = color
end
```

[t1]: https://springrts.com/wiki/Lua_Performance#TEST_1:_Localize
[t4]: https://springrts.com/wiki/Lua_Performance#TEST_4:_Determine_Maximum_And_Set_It_.28.27.3E.27_vs._max.29
[t8]: https://springrts.com/wiki/Lua_Performance#TEST_8:_Functions_As_Param_For_Other_Functions
[t9]: https://springrts.com/wiki/Lua_Performance#TEST_9:_for-loops
[t11]: https://springrts.com/wiki/Lua_Performance#TEST_11:_Buffered_Table_Item_Access
[t12.1]: https://springrts.com/wiki/Lua_Performance#TEST_12:_Adding_Table_Items_.28table.insert_vs._.5B_.5D.29
[t12.2]: https://springrts.com/wiki/Lua_Performance#TEST_12:_Adding_Table_Items_.28mytable_.3D.7B.7D_vs._mytable.3D.7B....7D.29
[t13]: https://springrts.com/wiki/Lua_Performance#Test_13