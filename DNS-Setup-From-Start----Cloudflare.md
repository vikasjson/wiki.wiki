# DNS setup for new domain

#### Step 1: Purchase a new domain.
> Purchase a new domain from any seller like Godaddy, Namecheap or from some other sellers.

#### Step 2: Create an account to Cloudflare Add that domain to Cloudflare.
> After adding the domain successfully to the Cloudflare it will give you the 2 DNS records. Update those 2 records to your domain from where you purchased the domain and continue the Cloudflare. It will take some time to verify the domain, once the domain is verified go to the DNS Tab it will show Some DNS records with some random IP Address delete all these records.

#### Step 3: Create a hosting in some hosting provider companies like Google Cloud, Digital Ocean, Linode, Amazon AWS etc.
> After creating hosting create an instance with your required configuration. Once the instance is created it will give you an external IP Address. Create these 2 records with that IP in Cloudflare.

| Record Type | Name | IP Address | TTL |
| --- | --- | --- | --- |
| A | example.com | server_ip_address | Auto |
| A | www | |server_ip_address |Auto |