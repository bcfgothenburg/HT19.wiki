## Quality control

Your data is currently saved as an <!--AffyBatch-->
`ExpressionFeatureSet` object, which cannot be handled by limma. The
function `rma()` in the package <!--affy--> `oligo` can do background
correction, normalization (quantile normalization) and return an
`ExpressionSet` object which limma can take care of. You can also decide
to skip the background correction and/or the normalization using the
normalize and background arguments, and you will still get an
`ExpressionSet` object that you can use in limma functions.

1.  Apply the `rma()` function to your raw data both with and without
    normalization and background correction, and save it as two new
    variables with suitable
    names

<!-- end list -->

2.  Your data is now stored as an `ExpressionSet` object. We will look
    at it using a boxplot. The `boxplot()` function does not take an
    ExpressionSet object as input since it expects a data frame or a
    matrix. Instead you can translate your ExpressionSet object to a
    data frame using the `exprs()` function.
      - Use the `boxplot()` function together with the `exprs()`
        function to create one boxplots for each of your two
        ExpressionSet objects. Also use the main argument to set
        suitable titles to the two plots.
    * At the top of the plot window in RStudio there is a button called Export that you can use to save your plots.
    * **Add the boxplots of both your data sets (with and without background correction and/or normalization) to your report.**
