# Updating-a-File-Through-a-Python-Algorithm

## Table of Contents
- [Project Description](#project-description)
- [Scenario](#scenario)
- [Task 1. Open the file that contains the allow list](#task-1-open-the-file-that-contains-the-allow-list)
- [Task 2. Read the file contents](#task-2-read-the-file-contents)
- [Task 3. Convert the string into a list](#task-3-convert-the-string-into-a-list)
- [Task 4. Iterate through the IP address list](#task-4-iterate-through-the-ip-address-list)
- [Task 5. Remove IP addresses that are on the remove list](#task-5-remove-ip-addresses-that-are-on-the-remove-list)
- [Task 6. Update the file with the revised list of IP addresses](#task-6-update-the-file-with-the-revised-list-of-ip-addresses)
- [Summary](#summary)

---

## Project Description
In this lab, I used Python to analyze and update an IP allow list for a healthcare company. My goal was to check the file for restricted IP addresses and remove any that appeared on the company’s remove list. This README explains how I built the algorithm, opened the files, and parsed their contents to keep the network secure.

---

## Scenario
I am a security professional working at a health care company. As part of my job, I'm required to regularly update a file that identifies the employees who can access restricted content. The contents of the file are based on who is working with personal patient records. Employees are restricted access based on their IP address. There is an allow list for IP addresses permitted to sign into the restricted subnetwork. There's also a remove list that identifies which employees I must remove from this allow list.

My task is to create an algorithm that uses Python code to check whether the allow list contains any IP addresses identified on the remove list. If so, I need to remove those IP addresses from the file containing the allow list.

---

## Task 1. Open the file that contains the allow list

The file that I want to open is called `"allow_list.txt"`. I assigned a string containing this file name to the `import_file` variable.

<img width="996" height="137" alt="Open the file that contains the allow list" src="https://github.com/user-attachments/assets/c2a31b63-155a-4d51-a588-0086d48d3816" />

Then, I used a `with` statement to open it. After this, I used the variable `file` to store the file while I worked with it inside the `with` statement.

<img width="995" height="65" alt="Open the file that contains the allow list2" src="https://github.com/user-attachments/assets/417d3c82-2f04-49fa-b274-a8a2a6221893" />

In my algorithm, I use the `with` statement and `open()` in read mode to open the allow list file. This lets me access the IP addresses stored in it, and `with` automatically closes the file when I’m done. In `with open(import_file, "r") as file:`, the first argument is the file I want to open and `"r"` tells Python to read it. The `as file` part creates a variable named `file` that I can use while working inside the `with` block.

---

## Task 2. Read the file contents

Next, I used the `.read()` method to convert the contents of the allow list file into a string so that I can read them. I stored this string in a variable called `ip_addresses`.

<img width="994" height="106" alt="Read the file contents" src="https://github.com/user-attachments/assets/910be56e-11e1-4ff3-8847-505ff4d48afa" />

When I open a file in read mode using `"r"`, I can use the `.read()` method to get all the file’s contents as a single string. In the code, I call `.read()` on the file variable inside the `with` statement and store the result in `ip_addresses`. This lets my program work with the text from `"allow_list.txt"` so I can organize and extract the data later.

The `print` output is displayed below:

<img width="996" height="382" alt="Read the file contents2" src="https://github.com/user-attachments/assets/ddf8ee19-2376-4c83-b241-3f6e1625d1aa" />

---

## Task 3. Convert the string into a list

In order to remove individual IP addresses from the allow list, the IP addresses need to be in a list format. Therefore, I used the `.split()` method to convert the `ip_addresses` string into a list.

<img width="994" height="76" alt="Convert the string into a list" src="https://github.com/user-attachments/assets/83f8b3ee-b780-4fe1-969b-1d45ee9f0151" />

The `.split()` function is used on a string to turn it into a list. I split `ip_addresses` so it’s easier to remove specific IPs from the allow list. Since the IPs are separated by spaces, `.split()` creates a list where each item is one IP address. I then saved this new list back into the `ip_addresses` variable.

The `print` output is displayed below:

<img width="994" height="131" alt="Convert the string into a list2" src="https://github.com/user-attachments/assets/b24a0404-6cf7-476b-beb4-71f233b064bd" />

---

## Task 4. Iterate through the IP address list

A second list called `remove_list` contains all of the IP addresses that should be removed from the `ip_addresses` list. I set up the header of a `for` loop that will iterate through the `ip_addresses`. I used `element` as the loop variable.

<img width="997" height="102" alt="Iterate through the ip address list" src="https://github.com/user-attachments/assets/76d24b54-77ab-40b4-b0ac-5e92114730f3" />

A `for` loop in Python lets you repeat code for every item in a sequence. In this algorithm, the loop goes through each IP address in `ip_addresses` and assigns each one to the variable `element`. The loop starts with the `for` keyword, and the keyword `in` tells Python which sequence to iterate through.

The `print` output is displayed below:

<img width="994" height="372" alt="Iterate through the ip address list2" src="https://github.com/user-attachments/assets/89a1a346-0085-4e0d-8db0-41b9942ee15f" />

---

## Task 5. Remove IP addresses that are on the remove list

In the body of my iterative statement, I added code that will remove all the IP addresses from the allow list that are also on the remove list. First, I created a conditional that evaluates if the loop variable `element` is part of the `ip_addresses` list. Then, within that conditional, I applied the `.remove()` method to the `ip_addresses` list and removed the IP addresses identified in the loop variable `element`. 

<img width="995" height="186" alt="Remove IP addresses that are on the remove list" src="https://github.com/user-attachments/assets/c14e0754-685e-4a34-b4bb-bd0b23b1f083" />

Inside the `for` loop, I added a conditional that checked whether the current item `element` was actually in the `ip_addresses` list. This prevents errors, because trying to remove something that isn’t there would cause a problem. If the `element` was found, I used `.remove()` on `ip_addresses` and passed in `element` so that each IP address in `remove_list` would be deleted from `ip_addresses`.

The `print` output is displayed below:

<img width="995" height="111" alt="Remove IP addresses that are on the remove list2" src="https://github.com/user-attachments/assets/11e280ff-0fa9-4b8a-8edf-2c0f4c14ebb4" />

---

## Task 6. Update the file with the revised list of IP addresses

Now that I removed these IP addresses from the `ip_address` variable, I can complete the algorithm by updating the file with this revised list. To do this, I first converted the `ip_addresses` list back into a string using the `.join()` method. I then applied `.join()` to the string `"\n"` in order to separate the elements in the file by placing them on a new line.

<img width="994" height="71" alt="Update the file with the revised list of IP addresses" src="https://github.com/user-attachments/assets/7596a93e-ef57-46ff-a15c-b5cac12017c1" />

Then, I used another `with` statement and the `.write()` method to write over the file assigned to the `import_file` variable.

<img width="993" height="137" alt="Update the file with the revised list of IP addresses2" src="https://github.com/user-attachments/assets/40a1c7ca-7f55-4e31-b3f9-c318a845a234" />

I used `"w"` as the second argument in the `open(`) function to open the file in `write` mode, which replaces anything already in the file. Inside the `with` statement, I used `.read()` to read in the updated allow list file and stored the contents of this in a `text` variable.

<img width="993" height="204" alt="Update the file with the revised list of IP addresses4" src="https://github.com/user-attachments/assets/0a17f08b-2eca-4b52-92f8-6915d8b97969" />

The `print` output is displayed below:

<img width="994" height="279" alt="Update the file with the revised list of IP addresses5" src="https://github.com/user-attachments/assets/6b4fb5f3-9b75-4396-8303-8dd33216caf4" />

---

## Summary

I created an algorithm that removes IP addresses listed in `remove_list` from the `"allow_list.txt"` file. I opened the file, read its contents as a string, and split that string into a list called `ip_addresses`. Then I looped through each IP in `remove_list` and removed it from `ip_addresses` if it was found. After that, I turned the list back into a string and wrote it over the original file so the updated allow list replaced the old one.

---
