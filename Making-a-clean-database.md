# Making a clean database

All the file variables are hard coded, inc. the basic input file and the database.


1.	Make dict, - reads html and creates a persistant dictionary, (this has parsing bugs)
2.	Run deletions - deletes a list of entries that fail with a hang, the urllib.request call
3.	show-bsc-sites, - Makes a pickle file of blogs.sun.com (bsc) sites
4.	Run x_bsc, - deletes the bsc sites from the dictionary
5.	Run Status, - uses urllib.request to see if sites still exist and marks the STATUS as "OK" or "N/A"
6.	Run x descriptions, deletes the dictionary entries where DESCRIPTION is NULL

## Notes

1 must be run first

2,3 & 4 must be rune before 5
