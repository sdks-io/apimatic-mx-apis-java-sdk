# Jobs

```java
JobsApi jobsApi = client.getJobsApi();
```

## Class Name

`JobsApi`


# Read Job

Use this endpoint to read the attributes of a specific job.
:::warning
New implementations shouldn't use this endpoint. It is maintained for compatibility with our Nexus API only.
:::

```java
CompletableFuture<ApiResponse<JobResponseBody>> readJobAsync(
    final String acceptVersion,
    final String userIdentifier,
    final String jobGuid)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |
| `userIdentifier` | `String` | Template, Required | Use either the user `id` you defined or the MX-defined user `guid`. See [MX-Defined GUIDs vs IDs Defined by You​](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |
| `jobGuid` | `String` | Template, Required | The unique identifier for the job. Defined by MX. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`JobResponseBody`](../../doc/models/job-response-body.md).

## Example Usage

```java
String acceptVersion = "v20250224";
String userIdentifier = "user_identifier6";
String jobGuid = "job_guid6";

jobsApi.readJobAsync(acceptVersion, userIdentifier, jobGuid).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

