# Classes #

### Csv ###

Read and write csv files.

```
Csv csv("./test.csv");
if (!csv.empty())
{
    for (size_t i = 0; i < csv.rows(); ++i)
    {
        for (size_t j = 0; j < csv.cols(); ++j)
        {
            printLine(csv.getCellValue(i, j));
        }
    }
}
```