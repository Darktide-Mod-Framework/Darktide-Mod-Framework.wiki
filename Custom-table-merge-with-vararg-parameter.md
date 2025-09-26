`table.merge_recursive_n = function (dest, ...)
    local dest = dest or {}
    local num_args = select('#', ...)
    local arg = {...}
    for i = 1, num_args do
        local source = arg[i]
        for key, value in pairs(source) do
            local is_table = type(value) == "table"
            if value == source then
                dest[key] = dest
            elseif is_table and type(dest[key]) == "table" then
                table.merge_recursive_n(dest[key], value)
            elseif is_table then
                dest[key] = table.clone(value)
            else
                dest[key] = value
            end
        end
    end
    return dest
end`