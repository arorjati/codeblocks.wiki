import time
import math, os
import boto
from filechunkio import FileChunkIO

c = boto.connect_s3()
b = c.get_bucket('forecasting-analytics')

source_path = '/local/home/metron/Forecasting/raw_data_new/FR_PMILE_data.20181021.txt'
source_size = os.stat(source_path).st_size

mp = b.initiate_multipart_upload('/eu_bridge_forecasting/Pmile_raw2/'+os.path.basename(source_path))
#print(os.path.basename('/eu_bridge_forecasting/Pmile_raw2/'+source_path))
print(mp)
chunk_size = 52428800

chunk_count = int(math.ceil(source_size / float(chunk_size)))
print(chunk_count)

for i in range(chunk_count):
    offset = chunk_size * i
    bytes = min(chunk_size, source_size - offset)
    with FileChunkIO(source_path, 'r', offset=offset,
                         bytes=bytes) as fp:
         mp.upload_part_from_file(fp, part_num=i + 1)

# Finish the upload
mp.complete_upload()