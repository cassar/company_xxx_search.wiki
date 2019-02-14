# Instance Variables

- The Query instance
- The Classification instance.

# Methods

# Comparable

```Ruby
include Comparable

attr_accessor :score, :query

def <=>(other)
  compare = score <=> other.score
  return compare unless compare.zero?

  query.number <=> other.query.number
end
```

## Weight

Each query and each page classification have weights assigned to each of their
elements such that a weight is equal to:

``` Ruby
def weight(i)
  i.nil? ? 0 : (N - i)
end

# N = A constant.
# a = The array of strings for either a Classification or a Query.
# i = The index of the element in the array (starting from 0).
```

## Score

The total score of a Relationship between a Classification and a Query is sum
  of the products of the weighs of a match in equivalent elements:

``` Ruby
def score(q, c)
  products = []
  q.each_with_index { |e, iq| products << (weight(iq) * weight(c.index(e))) }
  products.sum
end
# q = The instance of the Query array.
# c = The instance of the Classification array.
# e = The element to be checked.
# iq = The index of e in q.
```