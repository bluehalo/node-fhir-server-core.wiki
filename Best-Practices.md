Below are some guidelines about things you can try to do to stay as compliant and as secure as possible when using [node-fhir-server-core](https://github.com/Asymmetrik/node-fhir-server-core).

## Resources

### Translating resources between versions

We are currently not translating resources between versions. If a user makes a request to an `stu3` endpoint and your data is in `dstu2` format, we will not be attempting to translate that data for you or map any properties between versions. There are many cases where this conversion is simply not possible if you want to remain 100% compliant.  However, if you want to map the data yourself outside of core, you can make a best effort to map them in your implementation. We will cast anything that comes back from your services to it's version specific resource. For example, if a GET request comes in for `stu3/Patient/12`, whatever JSON you return will be used to create a new patient resource based on the stu3 spec.
