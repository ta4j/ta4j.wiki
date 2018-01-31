Improvements that should be implemented:

| Description                                       | Related tasks/pull requests | Priority        |
|---------------------------------------------------|:------------------------|:---------------|
|Decimal performance improvements (see also "Add possibility of choosing the underlying data type of Bars")| [32-digits precision in indicators ?](https://github.com/ta4j/ta4j/issues/113), [Extract interface of BigDecimal](https://github.com/ta4j/ta4j/issues/88), [PR #161](https://github.com/ta4j/ta4j/pull/161)|++++++
|Add possibility of **choosing the underlying data type of Bars** (Decimal, Double, Integer) (performance vs. precision)</li> -> **Extract Decimal interface**. **Write Decimal, Double and Integer implementations** <br/> -> Find a way to enable to choose between those implementations|[PR #161](https://github.com/ta4j/ta4j/pull/161),  [32-digits precision in indicators ?](https://github.com/ta4j/ta4j/issues/113), [Extract interface of BigDecimal](https://github.com/ta4j/ta4j/issues/88)|++++++
|Improve caching system. Find a way to let the last Bar uncached.</li>|[Handle partial ticks on TimeSeries](https://github.com/ta4j/ta4j/issues/149), [Improve caching system](https://github.com/ta4j/ta4j/issues/103), mdeverdelhan/ta4j#20, mdeverdelhan/ta4j#25, mdeverdelhan/ta4j#111, mdeverdelhan/ta4j#138, mdeverdelhan/ta4j#9 (comment), [PR #160](https://github.com/ta4j/ta4j/pull/160) | +++++
|Remove concept of constrained TimeSeries||+++
|Remove concept of maximum tick count (should only be part of a TimeSeries implementation)||+++
|Add indicator registering system to trading record (stop-loss, stop-gain)| | +++
|Update code to Java 8||+++|
|Add **more indicators** <br>[MVWAP](http://www.investopedia.com/articles/trading/11/trading-with-vwap-mvwap.asp), [HPI](http://www.metastock.com/customer/resources/taaz/?c=3&p=61), [Zigzag](http://stockcharts.com/school/doku.php?id=chart_school:technical_indicators:zigzag), Some of this [list](http://stockcharts.com/school/doku.php?id=chart_school:technical_indicators)| [Heikken ashi](https://github.com/ta4j/ta4j/issues/155), [Tom DeMark Sequential](https://github.com/ta4j/ta4j/issues/110), [Corrected Moving Average](https://github.com/ta4j/ta4j/issues/59), [KalmanFilterIndicator](https://github.com/ta4j/ta4j/issues/78) [Schaff Trend Cycle](https://github.com/ta4j/ta4j/issues/60) |++
|[Deploy snapshot automatically](http://xeiam.com/configure-travis-ci-to-deploy-snapshots/) | | +
|Indicators viewer example</li> | |+
|Clean mock objects</li> | |+
