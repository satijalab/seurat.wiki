In order to enable greater functionality, Seurat is compatible with both the S3 and S4 object systems. S3 is the "standard" R object system; it's what vectors, lists, matrices (lowercase 'm'), and data.frames all use under the hood. This object system is useful because it's simple; S3 generics and methods are easier to create than S4 methods. However, S3 objects aren't strictly typed, and anyone can force an S3 generic to use a certain method by changing an object's class. S4 objects, on the other hand, are strict and as such, S4 methods are specific to certain objects. Furthermore, while S3 methods can only dispatch on the class of one argument, S4 methods can dispatch on the class of multiple arguments. This means that one can have different methods for a `Seurat` and a `character` than a `Seurat` and a `numeric`. The downside of S4 methods is that to the end user, they're less user friendly than S3 methods, and S4 generics and methods require a greater amount of boilerplate than S3 generics and methods.

## S3

The preferred way to extend Seurat is by writing S3-style generics and methods. Like all R methods, they involve some boilerplate (generics) to set up, but it's a relatively small amount. Writing S3 generics is similar to writing normal functions, with only a couple of differences. First, they have two required arguments: the argument that determines the class for dispatching and `...` to pass other arguments to methods. Other arguments can be specified, but only if all methods would depend on these arguments. Second, the only thing an S3 generic needs to do is call [`UseMethod`](https://www.rdocumentation.org/packages/base/versions/3.5.1/topics/UseMethod) to allow R to dispatch based on the class of whatever the object is. The call to [`UseMethod`](https://www.rdocumentation.org/packages/base/versions/3.5.1/topics/UseMethod) should contain the name of the generic and the name of the argument that R should dispatch on.

The biggest benefit to S3 methods is user-friendliness; S3 methods provide tab-autocompletion for method-specific arguments, providing help messages along the way. In addition, S3 methods can use S3 generics declared by other packages, assuming the said generic has been imported before writing new methods. However, S3 generics cannot be internal and must be exported for R to properly dispatch associated methods. Furthermore, S3 methods are always exported and declared using Roxygen's `@method` tag. This means that a package's namespace will have n + 1 functions declared for every S3 generic, where n is the number of classes a method is declared for and the one extra is for the generic. Despite this drawback, S3 methods are how we recommend one extends Seurat unless one needs advanced functionality, such as multiple- or internal-dispatch.

```R
#' Some function
#'
#' Some function does something
#'
#' @param object An object
#' @param ... Arguments passed to other methods
#'
#' @return Some return value
#'
#' @export SomeFunction
#' @rdname SomeFunction
#'
SomeFunction <- function(object, ...) {
  UseMethod(generic = 'SomeFunction', object = object)
}

#' @param seurat.param A Seurat-specific paramter
#'
#' @describeIn SomeFunction Do something on Seurat objects
#' @export
#' @method SomeFunction Seurat
#'
SomeFunction.Seurat <- function(object, seurat.parm, ...) {
  # Do something
}
```

## S4

The alternative way of extending Seurat is using S4-style generics and methods. S4 methods allow one to write highly-specialized methods that enforce class-specificity and can change behaviour based on the classes of other objects provided to a function. These methods look like normal functions to the end user, but can do different things based on the class, or classes, of objects passed to it. This allows for highly-customized routines without cluttering a package's namespace, as only the generic function is exported. S4 methods can also be written for generics exported by other packages, assuming the said generic has been imported before writing new methods. Furthermore, generics and methods can be kept internally, and R will dispatch the appropriate method for an internal generic as if the generic was exported.

However, S4 methods have the drawback of not autocompleting arguments in the terminal or RStudio. This means that the user may need to keep documentation open while using these methods, which detracts from the user-friendliness of these methods. Finally, declaring S4 generics and methods requires writing more boilerplate code than S3 generics and methods. While S3 generics and methods are simply special function definitions, S4 generics and methods must be declared using [`setGeneric`](https://www.rdocumentation.org/packages/methods/versions/3.5.1/topics/setGeneric) and [`setMethod`](https://www.rdocumentation.org/packages/methods/versions/3.5.1/topics/setMethod) from the [methods](https://www.rdocumentation.org/packages/methods/versions/3.5.1) package. As such, we recommend S4 methods for anyone who needs method dispatch for internal functions only.

```R
# Use internal documentation (only '#' instead of "#'") for internal methods
#' Some function
#'
#' Some function does something
#'
#' @param object An object
#' @param ... Arguments passed to other methods
#'
#' @return Some return value
#'
#' @export SomeFunction
#'
methods::setGeneric(
  name = 'SomeFunction',
  def = function(object, ...) {
    return(standardGeneric(f = 'SomeFunction'))
  }
)

# Note, extra Roxygen notes needed if new parameters are specified
#' @param seurat.param A Seurat-specific parameter
#'
methods::setMethod(
  f = 'SomeFunction',
  signature = c('object' = 'Seurat'),
  definition = function(object, seurat.param, ...) {
    # Do something
  }
)

# An S4 method for when seurat.param is a character
methods::setMethod(
  f = 'SomeFunction',
  signature = c('object' = 'Seurat', 'seurat.param' = 'character'),
  definition = function(object, seurat.param, ...) {
    # Do another something
  }
)
```
