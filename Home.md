What is USD?
* Simply put, its a way to describe 3D scene hierarchies.

Limitations Takeaways
* “low-memory footprint, higher-latency data access”, ie) data saved directly in scenes should be very low, referencing data stored on disk. Need to ensure that bandwidth speeds are appropriate for pushing and pulling all of the needed data.

* USD does not allow for _interactive values_, files need to be recomposed or edited in order for changes to occur.

* Because of this, USD does not support _dynamic_ systems such as rigging which relies on fast dynamic computed data access. Instead you would save out the final animation data.

References
https://remedy-entertainment.github.io/USDBook/usd_primer.html
https://openusd.org/release/index.html