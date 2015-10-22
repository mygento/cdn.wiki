
# Image processing logic

![Alt text](http://g.gravizo.com/g?
  digraph G {
    aize ="4,4";
    helper_image[label="Catalog Image Helper"];
    module_image[label="Module Image Model"];
    module_helper[label="Module Helper"];
    helper_image_cache[label="is Cached?" shape="diamond"];
    helper_image -> helper_image_cache [label="Get url"];
    helper_image_cache
    product_image [label="Product Image", shape=box];
    product_image_cache[label="Product Image is Cached" shape="diamond"];
    magento -> save_image [weight=8];
    parse -> execute;
    main -> init [style=dotted];
    main -> cleanup;
    execute -> { make_string; printf}
    init -> make_string;
    edge [color=red];
    main -> printf [style=bold,label="100 times"];
    make_string [label="make a string"];
    node [shape=box,style=filled,color=".7 .3 1.0"];
    execute -> compare;
  }
)