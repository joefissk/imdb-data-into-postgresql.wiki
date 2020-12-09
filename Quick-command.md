This will prepare the TSV files for SQL import. Edit the first 2 lines below (using a decent text editor) with the correct filesystem paths, then paste the entire block of code into your terminal before you break for lunch.
CAUTION: only change `path/to/gz/downloads` and  `destination/directory` (do NOT change the backticks or the basename command)
```
for GZIPTSV in /path/to/gz/downloads/*.gz; do zcat $GZIPTSV > /destination/directory/`basename $GZIPTSV .gz`; done && \
cd /destination/directory && \
perl -p -i -e "s/\'/''/g" *.tsv && \
perl -p -i -e 's/\\N/NULL/g' *.tsv && \
perl -p -i -e "s/\t/','/g" *.tsv && \
perl -p -i -e "s/\'NULL\'/NULL/g" *.tsv && \
perl -p -i -e "s/^/('/" *.tsv && \
perl -p -i -e "s/$/'),/" *.tsv && \
sed -i "1s/'/\"/g" *.tsv && \
sed -i "1s/),$/)/" *.tsv && \
sed -i '2iVALUES' *.tsv && \
for FILENAME in *.tsv; do \
INSERT=`basename $FILENAME .tsv | sed 's/\./\_/'`; \
LINE="INSERT INTO imdbdump.$INSERT"; \
sed -i "1i$LINE" `basename $FILENAME`; \
done && \
for FILENAME in *.tsv; do truncate -s-2 `basename $FILENAME` && echo "" >> `basename $FILENAME`; done && \
perl -p -i -e "s/\'NULL\'/NULL/g" *.tsv