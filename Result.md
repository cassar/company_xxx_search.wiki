# Result

## Instance Variables

- A Query object.
- All Classification objects.

## Methods

### Compile

- Check the Query against all the Classifications.
- Organise the non zero scores.

``` Ruby
def compile
  classifications.each do |classification|
    relationship = Relationship.new(query, c)
    relationships << relationship unless relationship.score.zero?
  end
  relationships.sort.reverse
end
```

### to_s

Output to a form to be outputted.

``` Ruby
def to_s
  output = "Q#{@query.number}: "
  relationships.each do |relationship|
    output << "P#{relationship.page_number} "
  end
  output.strip
end
```