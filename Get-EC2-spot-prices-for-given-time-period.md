May be useful:

start = '2017-11-28T00:00:00.000Z'
end =   '2017-11-30T00:10:00.000Z'

history = conn.get_spot_price_history(\
   start_time=start, end_time=end, instance_type="c4.4xlarge",\
   product_description="Linux/UNIX",\
   availability_zone="us-east-1d")


Documentation:
http://boto.cloudhackers.com/en/latest/ref/ec2.html