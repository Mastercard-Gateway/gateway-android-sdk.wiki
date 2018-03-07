# 3-D Secure Authentication

## Custom Activity
To support 3-D Secure 1.0 transactions, the Gateway SDK provides an activity you may include in your app to help display HTML content and handle web-page redirects. You must first add the activity to your AndroidManifest.xml file:

```xml
<activity
    android:name="com.mastercard.gateway.android.sdk.Gateway3DSecureActivity"
    android:label="@string/gateway_3d_secure_authentication" />
```

To make use of this Activity, you must provide it with the HTML returned from the Check 3DS Enrollment call:

```java
Intent intent = new Intent(this, Gateway3DSecureActivity.class);
intent.putExtra(Gateway3DSecureActivity.EXTRA_HTML, html); // required
intent.putExtra(Gateway3DSecureActivity.EXTRA_TITLE, title);

startActivityForResult(intent, YOUR_3DS_REQUEST_CODE);
```

The authentication lifecycle will take place within the WebView contained in this activity and a status message (or error) will be returned to the calling Activity. To capture this return data, you should override the onActivityResult method within your activity.

```java
@Override
protected void onActivityResult(int requestCode, int resultCode, Intent data) {
    if (requestCode == YOUR_3DS_REQUEST_CODE) {
        if (resultCode == Activity.RESULT_OK) {
            // get the basic txn details
            String threeDSecureId = data.getStringExtra(Gateway3DSecureActivity.EXTRA_3D_SECURE_ID);
            SummaryStatus summaryStatus = (SummaryStatus) data.getSerializableExtra(Gateway3DSecureActivity.EXTRA_SUMMARY_STATUS);

            // check if there was an error during 3DS auth
            boolean error = data.getBooleanExtra(Gateway3DSecureActivity.EXTRA_ERROR, true);
            if (error) {
                // TODO do something on error
            } else {
                // TODO do something on success
            }
        } else {
            // TODO do something on cancel
        }

        return;
    }

    super.onActivityResult(requestCode, resultCode, data);
}
```

For added convenience, the Gateway class offers 2 methods to handle the lifecycle of the activity. To quickly launch the activity, you may call:

```java
Gateway gateway = new Gateway();
String html = "<html>HTML returned from Gateway Check 3DS Enrollment call</html>";
String title = "Title shown in toolbar";
gateway.start3DSecureActivity(activity, html, title);
```