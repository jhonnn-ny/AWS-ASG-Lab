# 📈 AWS Auto Scaling Group (ASG) Lab

## 📌 Overview

This project demonstrates the implementation of **AWS Auto Scaling Groups (ASG)** to automatically manage and scale EC2 instances based on demand.

The lab simulates a real-world scenario where application load varies, requiring dynamic scaling to ensure **high availability, performance, and cost optimization**.

---

## 🧱 Solution Architecture

The architecture is designed to automatically adjust capacity based on load:

1. Users access the application
2. Traffic reaches EC2 instances
3. Auto Scaling Group monitors metrics (e.g., CPU usage)
4. Instances are automatically launched or terminated
5. System maintains desired performance and availability

```id="q9zp7d"
User → Application → EC2 Instances (ASG)
                        ↑        ↓
                 Scale Out   Scale In
```

---

## ⚙️ Technologies Used

* AWS EC2
* AWS Auto Scaling Group (ASG)
* AWS CloudWatch (metrics & alarms)
* Launch Template
* Linux (Ubuntu)

---

## 🔄 Auto Scaling Strategy

### 🔹 Dynamic Scaling

* Scale-out triggered by high CPU utilization
* Scale-in triggered by low demand
* Automatic adjustment between:

  * Minimum capacity
  * Desired capacity
  * Maximum capacity

The ASG continuously ensures the number of instances matches the required capacity.

---

## 🩺 Health Checks & Self-Healing

* EC2 health checks monitor instance status
* Unhealthy instances are automatically terminated and replaced
* Ensures system reliability without manual intervention

---

## 🖥️ Environment

* EC2 instances managed by ASG
* Launch Template configured
* Multi-AZ deployment (optional for high availability)
* Open ports:

  * 22 (SSH)
  * 80 (HTTP)

---

## 📊 Simulated Results & Impact

This lab demonstrates real-world benefits of Auto Scaling:

* 🚀 **High Availability:** Maintains service during traffic spikes
* ⚡ **Performance Optimization:** Automatic scaling reduces latency under load
* 💰 **Cost Reduction:** Up to ~50% savings by scaling down during low usage
* 🔁 **Self-Healing:** 100% automatic replacement of unhealthy instances
* ⏱️ **Response Time to Load:** Scaling actions triggered within seconds/minutes

---

## 📈 DevOps & ATS Keywords

AWS • Auto Scaling • EC2 • Cloud Computing • High Availability • Scalability • Elasticity • CloudWatch • Monitoring • DevOps • Infrastructure • Performance Optimization • Cost Optimization • Load Management • Fault Tolerance • Reliability Engineering • Distributed Systems • Cloud Architecture • Automation

---

## 📈 Best Practices Applied

* Horizontal scaling architecture
* Use of CloudWatch metrics for automation
* Self-healing infrastructure design
* Separation of configuration using Launch Templates
* Cost-efficient resource management

---

## 🎯 Project Goals

* Understand Auto Scaling concepts in AWS
* Implement dynamic infrastructure scaling
* Simulate real-world traffic scenarios
* Build production-ready cloud architecture skills

---

## 🚀 Future Improvements

* Integrate with Elastic Load Balancer (ELB)
* Implement Target Tracking Scaling Policies
* Add predictive scaling
* Use Terraform for Infrastructure as Code (IaC)
* Combine with CI/CD pipeline for full automation

---

## 👨‍💻 Author

**Jhonatan Alves**
Aspiring Cloud & DevOps Engineer
Focus: AWS | Scalability | Automation

---

## 📬 Contact

* LinkedIn: https://www.linkedin.com/in/jhonatan-alves0
* GitHub: https://github.com/jhonnn-ny

---

## ⭐ Final Notes

This project showcases the implementation of **scalable and resilient cloud infrastructure**, highlighting key DevOps principles such as automation, elasticity, and high availability.

It reflects real-world scenarios where systems must dynamically adapt to changing demand while maintaining performance and minimizing costs.

Open to feedback and collaboration.


# AWS-ASG-Lab
Creating Auto Scaling Group with CLI (Linux)
### **Task 1.3: Creating a new EC2 Instance**

In this task, you use the AWS CLI to create a new instance that hosts a web server.

1. To inspect the UserData.txt script that was installed for you as part of the Command Host creation, run the following command:
    
    ```
    
    more UserData.txt
    ```
    
    This script performs a number of initialization tasks, including updating all installed software on the box and installing a small PHP web application that you can use to simulate a high CPU load on the instance. The following lines appear near the end of the script:
    
    ```
    
    find -wholename /root/.*history -wholename /home/*/.*history -exec rm -f {} \;find / -name 'authorized_keys' -exec rm -f {} \;rm -rf /var/lib/cloud/data/scripts/*
    ```
    
    These lines erase any history or security information that might have accidentally been left on the instance when the image was taken.
    
2. At the top of this page, choose **Details**, and choose **Show**.
3. Copy the **KEYNAME**, **AMIID**, **HTTPACCESS**, and **SUBNETID** values into a text editor document, and then choose **X** to close the **Credentials** panel.
4. In the following script, replace the corresponding text with the values from the previous step.
    
    ```
    
    aws ec2 run-instances --key-name KEYNAME --instance-type t3.micro --image-id AMIID --user-data file:///home/ec2-user/UserData.txt --security-group-ids HTTPACCESS --subnet-id SUBNETID --associate-public-ip-address --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=WebServer}]' --output text --query 'Instances[*].InstanceId'
    ```
    
5. Enter your modified script into the terminal window, and run the script.
    
    The output of this command provides you with an **InstanceId**. Subsequent steps in this lab refer to this value as **NEW-INSTANCE-ID**. Replace this value as needed throughout this lab.
    
6. Copy and paste the **InstanceId** value into a text editor to use later.
7. To use the aws ec2 wait instance-running command to monitor this instance's status, replace *NEW-INSTANCE-ID* in the following command with the **InstanceID** value that you copied in the previous step. Run your modified command.
    
    ```
    
    aws ec2 wait instance-running --instance-ids NEW-INSTANCE-ID
    ```
    
    Wait for the command to return to a prompt before proceeding.
    
    Your instance starts a new web server. To test that the web server was installed properly, you must obtain the public DNS name.
    
   ![1](https://github.com/user-attachments/assets/d3af9637-2cd8-41ae-a242-49288c059492)

   
![2](https://github.com/user-attachments/assets/b2cbf54c-be37-4636-a1a5-f6ca494ae2a6)

  
    
8. To obtain the public DNS name, in the following command, replace *NEW-INSTANCE-ID* with the value that you copied previously, and run your modified command:
    
    ```
    
    aws ec2 describe-instances --instance-id NEW-INSTANCE-ID --query 'Reservations[0].Instances[0].NetworkInterfaces[0].Association.PublicDnsName'
    ```
    
9. Copy the output of this command without the quotation marks.
    
    The value of this output is referred to as **PUBLIC-DNS-ADDRESS** in the next steps.
    
10. In a new browser tab, enter the output that you copied from the previous step.
    
    It could take a few minutes for the web server to be installed. Wait 5 minutes before continuing to the next steps.
    
    Do not choose **Start Stress** at this stage.
    
    ![3](https://github.com/user-attachments/assets/e7b96094-be25-409f-8646-959267d0828b)

    ![5](https://github.com/user-attachments/assets/86ac9844-7abc-4d72-92c4-ce49809d382b)

    
    
11. In the following command, replace *PUBLIC-DNS-ADDRESS* with the value that you copied in the previous steps, and then run your modified command.
    
    ```
    
    http://PUBLIC-DNS-ADDRESS/index.php
    ```
    
    If your web server does not appear to be running, check with your instructor.
    

### **Task 1.4: Creating a Custom AMI**

In this task, you create a new AMI based on that instance that you just created.

1. To create a new AMI based on this instance, in the following aws ec2 create-image command, replace *NEW-INSTANCE-ID* with the value that you copied previously, and run your adjusted command:
    
    ```
    
    aws ec2 create-image --name WebServerAMI --instance-id NEW-INSTANCE-ID
    ```
    

By default, the aws ec2 create-image command restarts the current instance before creating the AMI to ensure the integrity of the image on the file system. While your AMI is being created, proceed to the next task.

![6](https://github.com/user-attachments/assets/0cb86e37-b78e-448d-bade-19ce22dfef3a)

## **Task 2: Creating an auto scaling environment**

In this section, you create a load balancer that pools a group of EC2 instances under a single Domain Name System (DNS) address. You use auto scaling to create a dynamically scalable pool of EC2 instances based on the image that you created in the previous task. Finally, you create a set of alarms that scale out or scale in the number of instances in your load balancer group whenever the CPU performance of any machine within the group exceeds or falls below a set of specified thresholds.

You can perform the following task by using either the AWS CLI or the AWS Management Console. For this lab, you use the AWS Management Console.

### **Task 2.1: Creating an Application Load Balancer**

In this task, you create a load balancer that can balance traffic across multiple EC2 instances and Availability Zones.

1. On the EC2 Management Console, in the left navigation pane, locate the **Load Balancing** section, and choose **Load Balancers**.
2. Choose **Create load balancer**.
3. In the **Load balancer types** section, for **Application Load Balancer**, choose **Create**.
4. On the **Create Application Load Balancer** page, in the **Basic configuration** section, configure the following option:
    - For **Load balancer name**, enter `WebServerELB`
5. In the **Network mapping** section, configure the following options:
    - For **VPC**, choose **Lab VPC**.
    - For **Mappings**, choose both Availability Zones listed.
        - For the first Availability Zone, choose **Public Subnet 1**.
        - For the second Availability Zone, choose **Public Subnet 2**.
        
       ![7](https://github.com/user-attachments/assets/66c8ddb7-a2c2-4fdc-82a2-e040b9ddf3c0)

        
        These options configure the load balancer to operate across multiple Availability Zones.
        
6. In the **Security groups** section, choose the **X** for the **default** security group to remove it.
7. From the **Security groups** dropdown list, choose **HTTPAccess**.
    
    The **HTTPAccess** security group has already been created for you, which permits HTTP access.
    
8. In the **Listeners and routing** section, choose the **Create target group** link.
    
    **Note:** This link opens a new browser tab with the **Create target group** configuration options.
    
  ![8](https://github.com/user-attachments/assets/198173b2-6b7c-49c0-b8a3-a90d0eb4df09)

    
9. On the **Specify group details** page, in the **Basic configuration** section, configure the following options:
    - For **Choose a target type**, choose **Instances**.
    - For **Target group name**, enter `webserver-app`
10. In the **Health checks** section, for **Health check path**, enter `/index.php`
11. At the bottom of the page, choose **Next**.
12. On the **Register targets** page, choose **Create target group**.
    
    Once the target group has been created successfully, close the **Target groups** browser tab.
    
  ![9](https://github.com/user-attachments/assets/15d8e962-4aaf-425c-ab6b-ce0e51652a5e)

    
13. Return to the **Load balancers** browser tab, and locate the **Listeners and routing** section. For **Default action**, choose  **Refresh** to the right of the **Forward to** dropdown list.
14. From the **Forward to** dropdown list, choose **webserver-app**.
15. At the bottom of the page, choose **Create load balancer**.

You should receive a message similar to the following:

 Successfully created load balancer: WebServerELB

1. To view the **WebServerELB** load balancer that you created, choose **View load balancer**.
2. To copy the **DNS name** of the load balancer, use the copy option , and paste the DNS name into a text editor.

You need this information later in the lab.

## **Task 2.2: Creating a launch template**

In this task, you create a launch template for your Auto Scaling group. A launch template is a template that an Auto Scaling group uses to launch EC2 instances. When you create a launch template, you specify information for the instances, such as the AMI, instance type, key pair, security group, and disks.

1. On the EC2 Management Console, in the left navigation pane, locate the **Instances** section, and choose **Launch Templates**.
2. Choose **Create launch template**.
3. On the **Create launch template** page, in the **Launch template name and description** section, configure the following options:
    - For **Launch template name - *required***, enter `web-app-launch-template`
    - For **Template version description**, enter `A web server for the load test app`
    - For **Auto Scaling guidance**, select  **Provide guidance to help me set up a template that I can use with EC2 Auto Scaling**.
4. In the **Application and OS Images (Amazon Machine Image) - required** section, choose the **My AMIs** tab.
    
    Notice that **WebServerAMI** is already chosen.
    
5. In the **Instance type** section, choose the **Instance type** dropdown list, and choose **t3.micro**.
6. In the **Key pair (login)** section, confirm that the **Key pair name** dropdown list is set to **Don't include in launch template**.
    
    Amazon EC2 uses public key cryptography to encrypt and decrypt login information. To log in to your instance, you must create a key pair, specify the name of the key pair when you launch the instance, and provide the private key when you connect to the instance.
    
![10](https://github.com/user-attachments/assets/f97911df-fba3-46d2-8995-339b29621051)



**Note:** In this lab, you do not need to connect to the instance.

1. In the **Network settings** section, choose the **Security groups** dropdown list, and choose **HTTPAccess**.
    
    When you launch an instance, you can pass user data to the instance. The data can be used to run configuration tasks and scripts.
    
2. Choose **Create launch template**.
    
    You should receive a message similar to the following:
    

 Successfully created web-app-launch-template.

1. Choose **View launch templates**.

## **Task 2.3: Creating an Auto Scaling group**

In this task, you use your launch template to create an Auto Scaling group.

1. Choose  **web-app-launch-template**, and then from the **Actions**  dropdown list, choose **Create Auto Scaling group**.

![11](https://github.com/user-attachments/assets/83a6c723-68db-4026-8924-c55b041a0cee)


1. On the **Choose launch template or configuration** page, in the **Name** section, for **Auto Scaling group name**, enter `Web App Auto Scaling Group`
![12](https://github.com/user-attachments/assets/45a5c140-ab45-49bd-a544-40237e1873c8)


1. Choose **Next**.
2. On the **Choose instance launch options** page, in the **Network** section, configure the following options:
    - From the **VPC** dropdown list, choose **Lab VPC**.
    - From the **Availability Zones and subnets** dropdown list, choose **Private Subnet 1 (10.0.2.0/24)** and **Private Subnet 2 (10.0.4.0/24)**.
    
  ![13](https://github.com/user-attachments/assets/1fe2203a-d586-45d3-ac96-e50b3f355caf)

    
3. Choose **Next**.
4. On the **Configure advanced options – *optional*** page, configure the following options:
    - In the **Load balancing – *optional*** section, choose **Attach to an existing load balancer**.
    - In the **Attach to an existing load balancer** section, configure the following options:
        - Choose **Choose from your load balancer target groups**.
        - From the **Existing load balancer target groups** dropdown list, choose **webserver-app | HTTP**.
    - In the **Health checks** section, under **Additional health check types**, select  **Turn on Elastic Load Balancing health checks**.
    
   ![14](https://github.com/user-attachments/assets/e24dfed2-e3e2-4e6f-89b2-fbd9ed5f7746)

    
5. Choose **Next**.
6. On the **Configure group size and scaling policies – *optional*** page, configure the following options:
    - In the **Group size – *optional*** section, enter the following values:
        - **Desired capacity**:`2`
        - **Minimum capacity**: `2`
        - **Maximum capacity**: `4`
    - In the **Scaling policies – *optional*** section, configure the following options:
        - Choose  **Target tracking scaling policy**.
        - For **Metric type**, choose **Average CPU utilization**.
        - For **Target value**, enter `50`
        
       ![15](https://github.com/user-attachments/assets/8dbccaa6-d8be-4cba-aba3-87ec9fe0c4ed)

        
        This change tells auto scaling to maintain an average CPU utilization across all instances of 50 percent. Auto scaling automatically adds or removes capacity as required to keep the metric at or close to the specified target value. It adjusts to fluctuations in the metric due to a fluctuating load pattern.
        
7. Choose **Next**.
8. On the **Add notifications – *optional*** page, choose **Next**.
9. On the **Add tags – *optional*** page, choose **Add tag** and configure the following options:
    - For **Key**, enter `Name`
    - For **Value - optional**, enter `WebApp`
10. Choose **Next**.
11. On the **Review** page, choose **Create Auto Scaling group**.
    
    These options launch EC2 instances in private subnets across both Availability Zones.
    
    Your Auto Scaling group initially shows an **Instances** count of zero, but new instances will be launched to reach the desired count of two instances.
    
    **Note**: If you experience an error related to the t3.micro instance type not being available, then rerun this task by choosing the t2.micro instance type instead.
    

### **Task 3: Verifying the auto scaling configuration**

In this task, you verify that both the auto scaling configuration and the load balancer are working by accessing a pre-installed script on one of your servers that will consume CPU cycles, which invokes the scale out alarm.

1. In the left navigation pane, choose **Instances**.
    
    Two new instances named **WebApp** are being created as part of your Auto Scaling group. While these instances are being created, the **Status check** for these two instances is *Initializing*.
    
    Observe the **Status check** field for the instances until the status is *2/2 checks passed*. Wait for the two new instances to complete initialization before you proceed to the next step.
    
    You might need to choose  **Refresh** to see the updated status.
    
   ![16](https://github.com/user-attachments/assets/2880463c-9fb1-4872-aead-043a4db9ba92)

    
2. Once the instances have completed initialization, in the left navigation pane in the **Load Balancing** section, choose **Target Groups**, and then select  your target group, **webserver-app**.
3. On the **Targets** tab, verify that two instances are being created. Refresh this list until the **Health status** of these instances changes to *healthy*.

You can now test the web application by accessing it through the load balancer.

![17](https://github.com/user-attachments/assets/4a103300-2d6f-4d41-93ca-32c1f08bc754)

### **Task 4: Testing auto scaling configuration**

1. Open a new web browser tab, and paste the **DNS name** of the load balancer that you copied earlier into the address bar, and press Enter.
2. On the web page, choose **Start Stress**.
    
    This step calls the application **stress** in the background, which causes the CPU utilization on the instance that serviced this request to spike to 100 percent.
    
3. On the EC2 Management console, in the left navigation pane in the **Auto Scaling** section, choose **Auto Scaling Groups**.
4. Select  **Web App Auto Scaling Group**.
5. Choose the **Activity** tab.
    
    After a few minutes, you should see your Auto Scaling group add a new instance. This occurs because Amazon CloudWatch detected that the average CPU utilization of your Auto Scaling group exceeded 50 percent, and your scale-up policy has been invoked in response.
    
    You can also check the new instances being launched on the EC2 Dashboard.
    
  ![18](https://github.com/user-attachments/assets/5d680f59-03de-484c-b445-f84a9a0bb57d)

    

## **Conclusion**

- Created an EC2 instance by using an AWS CLI command
- Created a new AMI by using the AWS CLI
- Created an Amazon EC2 launch template
- Created an Amazon EC2 Auto Scaling launch configuration
- Configured scaling policies and created an Auto Scaling group to scale in and scale out the number of servers based on variable load
