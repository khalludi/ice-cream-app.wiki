## Notes On Data Changes

- The Haagen Dazs review table has three extra rating columns. These are set to 0 if they were not filled out by the reviewer.
- Most photos are < 65Kb and should fit under a BLOB type, however, a select few are above the limit. Therefore, we are using the MEDIUMBLOB type for photos. The images are such low quality that they will most likely look horrible on modern mobile screens with high retina density.