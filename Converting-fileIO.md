`pyDbfIO` passes. just need to sprinkle `encode` and `decode` around in the right places. (*fixed 22 MAR 2015*)

`arcgis_swm` similarly (*fixed 22 MAR 2015*)

`csvWrapper` needed one, but then is also throwing an error with inheritance of `next` from `FileIO.FileIO.` Not sure what to do there yet. 

Rest are okay til `gwt.` it's getting exceptions in reading DBFs and having key errors in the neighborlists. (*fixed 22 MAR 2015*)

Then fine til `pyShpIO`. Seems like an encoding issue, with typeerrors about `str or None, not bytes` and one error with typeconversion. Error points back to an unpack in `pysal.utils.shapefile.get_shape`

`wk1` is having a struct issue, probably another encoding issue. (*fixed 22 MAR 2015*)



