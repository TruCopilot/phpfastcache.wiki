Unsupported key characters follow: `{}()/\@:`

Here's a method to filter key characters. I am using this method instead of `preg_replace` as I believe it is faster.

```php
private function _filter_key(string $key) {
    $chars = [
        "{" => "rcb",
        "}" => "lcb",
        "(" => "rpn",
        ")" => "lpn",
        "/" => "fsl",
        "\\" => "bsl",
        "@" => "ats",
        ":" => "cln"
    ];
    
    foreach ($chars as $character => $replacement) {
        if (strpos($key, $character)) {
            $key = str_replace($character, "~".$replacement."~", $key);
        }
    }
    
    return $key;
}
```