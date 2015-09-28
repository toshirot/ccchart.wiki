# ccchart
This is a Simple and Realtime JavaScript chart that does not depend on libraries such as jQuery or google APIs.

## How to use
jsfiddle.net: [http://jsfiddle.net/UkdvS/461/](http://jsfiddle.net/UkdvS/461/)
<pre>
<script src="http://ccchart.org/js/ccchart.js" charset="utf-8"></script>
<canvas id="hoge"></canvas>
<script>
var chartdata1 = {

  "config": {
    "title": "Line Chart",
    "subTitle": "simple line chart",
    "type": "line",
    "lineWidth": 4,
    "colorSet": ["red","orange"],
    "bgGradient": {
            "direction":"vertical",
            "from":"#777",
            "to":"#000"
          },
    "useMarker": "maru",
    "markerWidth": 12
  },

  "data": [
    ["Year",2007,2008,2009,2010,2011,2012,2013],
    ["tea",435,332,524,688,774,825,999],
    ["coffee",600,335,584,333,457,788,900],
  ]
};
ccchart.init('hoge', chartdata1)
</script></pre>