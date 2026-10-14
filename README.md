# 10 minute - timed skill test for a Java Engineer

## Task

`selectListings` in `java/Main.java` returns the catalog unchanged. Make it print the residential listings a buyer sees when they ask for a modeled yield of at least 6. The array must match the reference query in Step 3.

Do the work in this order.

1. **Keep.** A listing stays when `type` is `Residential` and `yieldPercent` is at least 6. The bound is closed: 6 stays in. Compare the `yieldPercent` already stored on the listing.

2. **Order.** Sort what remains by `yieldPercent`, highest first. When two yields are equal, the lower `id` comes first. Both rules belong in one `Comparator`. `List.sort` is a stable TimSort: a return of 0 keeps the earlier row, so catalog order is not your tie-break. Compare yields with `Double.compare` or `comparingDouble`. Subtracting two doubles is not a comparator. Reverse only the yield key. `reversed()` after `thenComparingInt` reverses `id` as well, and the lower id sorts last.

3. **Note.** Set `modeledIncomeNote` on each kept listing to `"{yieldPercent}% modeled annual yield"`, using that listing's own `yieldPercent`. Append the number the way Java prints that `double`. Leave the decimal places as they are: `8.4` stays `8.4`.

Array order matters. Field order inside each object does not.

Leave the existing API unchanged, and do not call it from your program. `main` already reads the catalog.

### Coding style

- Edit only `selectListings`. Leave `main`, `findCatalog`, and `Property` alone. The `modeledIncomeNote` field is already on the class.
- Use the JDK. `Comparator` covers the order. Do not add a dependency, and do not add a file.
- Keep the style of `java/Main.java`: four-space indent and the fields already written.

## Steps

### 1. Create your branch from the project root before you change any code:

```bash
git checkout -b John-david-1998-03-01
```

### 2. Run the current API from the project root and leave that terminal open:

```bash
cd backend
npm install
npm run dev
```

The API listens on http://localhost:4000.

### 3. Coding and test

Implement the task above, then run your result from the project root:

```bash
cd java
javac -cp lib/gson-2.11.0.jar Main.java
java -cp ".;lib/gson-2.11.0.jar" Main
```

Read the API result in another terminal, from the project root:

```bash
curl.exe "http://localhost:4000/api/properties?type=Residential&minYield=6&sort=yieldPercent&order=desc"
```

Pass if the parsed JSON is the same array, in the same order, as http://localhost:4000/api/properties?type=Residential&minYield=6&sort=yieldPercent&order=desc.
