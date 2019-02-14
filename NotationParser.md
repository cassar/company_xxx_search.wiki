# Instance Variables

- queries : The array containing the notation instances representing the
  queries.
- classifications: The array containing the notation instances representing
  classifications.

# Constants

- 1..10 - The range of the number of keywords.
- 'P ' - Classification identifier.
- 'Q ' - Query identifier.

# Methods

## Divide Notation

- Split the text base on the new line characters.
- For each line.
  - Split the string along 1 or more spaces and make into an array.
    - Raise exception if elements falls out of the accepted range. (+1 to
      account for the identifiers.)
  - Divide based on first element either P or Q
    - Raise exception if not either of these.
  - Initialise Notation instance based on the array minius first element and the
    current length of either the queries or classifications arrays.
