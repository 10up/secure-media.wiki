### Can activate the plugin without any error
The plugin should be installed and activated without any error or trouble.

**Test Steps**

1. Download the Plugin zip from Woo account or [Github](https://github.com/10up/secure-media/releases) 
1. Install the plugin zip in the Plugin Uploader screen of the store

**Expected Result**

The plugin should be installed and activated successfully without any errors or warnings. The plugin should be listed in the "Installed Plugins" section and marked as "Active."

---

### Verify that the user can configure S3 Media setting.

**Test Steps:**

1. Log in to the WordPress Admin dashboard.
1. Click on "Settings" in the left-hand menu.
1. Go to the "Media" section.
1. Fill in the mandatory fields under the "AWS Settings" section.
1. Click on "Save Settings."

**Expected Result:**

1. The AWS Settings should be saved successfully without any errors.

<details>
  <summary>Screenshot</summary>

<img width="1219" alt="image" src="https://github.com/user-attachments/assets/7a730b95-6d2c-48e1-a691-9b15cab99192">

</details>

---

### Media should be store in S3 Bucket

Verify that media associated with non-public posts in S3 is stored with private visibility and that the media is correctly uploaded to the S3 bucket.

**Test steps:**

1. Log in to the WordPress Admin dashboard.
1. Create a new post:
1. Navigate to "Posts" > "Add New."
1. Add a title and content as needed.
1. Add an Image Block to the post:
1. Click the "+" button to add a block.
1. Choose the "Image" block.
1. Upload an image using the Image Block.
1. Publish the post.
1. Check the published post to ensure that the image is correctly displayed.
1. Verify that the uploaded image is stored in the specified S3 bucket with the correct visibility settings.

**Expected Result:**

1. The uploaded image in the post should be successfully stored in the S3 bucket.
1. The image should have private visibility if the post is non-public.
1. The image should be accessible from the S3 bucket only if the appropriate permissions are set, and should display correctly in the post.

---
