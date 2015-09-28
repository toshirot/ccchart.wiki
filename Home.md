# ccchart
This is a Simple and Realtime JavaScript chart that does not depend on libraries such as jQuery or google APIs.

## How to use

      <ol>
      <li>Write the <code>&lt;script src="<a href="http://ccchart.com/js/ccchart.js" target="js">ccchart.js</a>" charset="utf-8"&gt;&lt;/script&gt;</code>, 
      <li>Write the <code>&lt;canvas id="hoge"&gt;&lt;/canvas&gt;</code>, 
      <li>And enjoy following sample codes & customize!
      </ol>

#### Default Sample
jsfiddle.net: [http://jsfiddle.net/UkdvS/463/](http://jsfiddle.net/UkdvS/463/)
<code><pre>&lt;script src="http://ccchart.org/js/ccchart.js" charset="utf-8">&lt;/script>
&lt;canvas id="hoge">&lt;/canvas>
&lt;script>
var chartdata0 = {
  "config": {
    "title": "Default Line Chart",
    "subTitle": "Default line chart"
  },
  "data": [
    ["Year",2007,2008,2009,2010,2011,2012,2013],
    ["tea",435,332,524,688,774,825,999],
    ["coffee",600,335,584,333,457,788,900],
  ]
};
ccchart.init('hoge', chartdata0);
&lt;/script></code></pre>

#### Add some config properties
jsfiddle.net: [http://jsfiddle.net/UkdvS/461/](http://jsfiddle.net/UkdvS/461/)
<code><pre>&lt;script src="http://ccchart.org/js/ccchart.js" charset="utf-8">&lt;/script>
&lt;canvas id="hoge">&lt;/canvas>
&lt;script>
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
&lt;/script></code></pre>

#### If the chart type to Bar
Change the config.type property to "bar".<br>
jsfiddle.net: [http://jsfiddle.net/UkdvS/465/](http://jsfiddle.net/UkdvS/465/)
<code><pre>&lt;script src="http://ccchart.org/js/ccchart.js" charset="utf-8">&lt;/script>
&lt;canvas id="hoge">&lt;/canvas>
&lt;script>
var chartdata0 = {
  "config": {
    "title": "bar Chart",
    "subTitle": "bar chart",
    "type": "bar"
  },
  "data": [
    ["Year",2007,2008,2009,2010,2011,2012,2013],
    ["tea",435,332,524,688,774,825,999],
    ["coffee",600,335,584,333,457,788,900],
  ]
};
ccchart.init('hoge', chartdata0);
&lt;/script></code></pre>