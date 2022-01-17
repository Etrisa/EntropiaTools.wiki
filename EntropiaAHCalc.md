Download: https://github.com/Etrisa/EntropiaTools/archive/refs/heads/master.zip

## Why?
Because figuring out what stacksize at what price to get a desired markup% in duckling annoying.

(Yes, duckling. That's intentional)

## How to use:
_Unpack, right click file and run with PowerShell_

1: Input the total number of items you want to sell.
  Example using Animal Hide
> 2095

2: Input total TT value of those items.
> 20.95

3: Input the LOW end of the markup in % you want. This can be with decimals, 105.55
> 105

4: Input the HIGH end of the markup in % you want. This can be with decimals, 107.88
> 108

## The result
As shown with the above example values.

    nItems SellAmount Markup   PEDProfit
    ------ ---------- ------   ---------
      2038         22 107,95 %      1,04
      2039         22 107,90 %      1,02
      2041         22 107,79 %      1,02
      2040         22 107,84 %      1,02
      2042         22 107,74 %         1
      2043         22 107,68 %         1     
      2044         22 107,63 %      0,98     
      2045         22 107,58 %      0,98     
      1945         21 107,97 %      0,98     
      2047         22 107,47 %      0,96

## ToDo
Possibly implement splitting of large quantities of stacks, as of know this can be achived by manually splitting the stack into the rough desired value.

Make this in something else so that it can be published on a regular website.