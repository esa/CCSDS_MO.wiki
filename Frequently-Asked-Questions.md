# Is a subscription needed to receive telemetry? / How does _commanding in the blind_ work?
This is foreseen using hardcoded aggregations, as written in the [M&C book, page 2-11](https://public.ccsds.org/Pubs/522x1b1.pdf):
> ## 2.11.2 AUTOMATIC PUBLISH OF AGGREGATIONS
> In many situations it is expected that basic summary or overview information about the state of a system or spacecraft be published without an initial consumer request. For example, for safety reasons it is normal for a spacecraft to broadcast basic status information when in recovery/safe mode to help diagnose any communication issues that might exist.
> Whilst no operations for this situation have been explicitly defined it should be noted that it is completely valid for a service provider to publish these aggregation updates without having received a subscription request from a consumer. In this situation the registration request from the consumer is hardcoded into the provider application, the MO publish/subscribe concept is not modified but in effect parts of it have been hardcoded into
> the deployment.
