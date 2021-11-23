Migration of GEMP behind an Application Load Balancer
=========================



## Summary

* The GEMP server instance and RDS database are currently operating from a different Virtual Private Cloud (VPC) than the Web services instance and RDS database.
* The GEMP server and RDS database will be moved to the Web services VPC.
* The GEMP server will be added to the Application Load Balancer (ALB) used by the Web Services.
* The use of an [ALB](https://aws.amazon.com/elasticloadbalancing/application-load-balancer/) will provide:
  - **TLS certificate management** handled, automatically, by AWS instead of manually through LetsEncrypt.
  - **Sticky Sessions** which will allow for the eventual load balancing of multiple GEMP servers to handle load.
  - **Source IP based blocking** of requests.
  - **Container support** for future migrations off of EC2 on to ECS containers.
  - **User authentication** integration with Cognito
  - **DDoS Protection** thanks to [Amazon Shield](https://aws.amazon.com/shield/features/)


![](alb/gemp_server_move.png)



## Migration Steps

### Step 1: VPC Peering<br />Step 2: Clone GEMP server in to new VPC<br />Step 3: Configure ALB to answer gemp.starwarsccg.org

* VPC Peering allows network traffic to be routable between VPC's .
* With VPC peering, the GEMP server can be pro-actively moved to the new VPC, and tested behind the ALB, while not disrupting the current production server.

![](alb/step123.png)

### Step 4: Remove NGinX. ALB will handle session management.

* Session management will be handled by the ALB in the future state.
* NGinX is not required and will be removed.

![](alb/step4.png)

### Step 5: Update DNS to point at ALB

* Once testing is complete, the DNS for `gemp.starwarsccg.org` will be updated to point at the ALB endpoint.
* No downtime is expected.

![](alb/step5.png)

### Step 6: Database Backed up and Restored in New VPC.

* There will need to be a maintenance window for the backup and restoration of the database inside the new VPC.
* The downtime window should be no more than 1 hour.
* Once moved, the old EC2 Instance and RDS Server will be stopped.

![](alb/step6.png)



## How the Application Load Balancer (ALB) Works

### Routing incoming requests based on URI

* Because TLS terminates on the ALB, the ALB can inspect the incoming request URI and route it to an appropriate **Target Group** backend.
* Target Groups are defined based on listening port, such as `tcp:443` for the `apache2` webserver that hosts the WordPress sites and phpBB forum.

![](alb/how_alb_works.png)

### TLS Certificate automatically provided by Amazon Certificate Manager (ACM)

* TLS certificates are provided by AWS out of the box.
* All TLS certificate rotation is handled automatically.

![](alb/starwarsccg_org_acm_ssl.png)



