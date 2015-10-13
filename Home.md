# SPACE4Cloud 
## Performance and Costs Assessment Tool
SPACE4Cloud (System PerformAnce and Cost Evaluation on Cloud) is a tool for specification, assessment
and optimisation of QoS characteristics for Cloud applications. It allows users to describe a
software architectures by means of Palladio Component Models (PCMs) and to enrich them by including
Cloud specific attributes (see [MODAClouds Deliverable D5.2.2](http://www.modaclouds.eu/wp-content/uploads/2012/09/MODAClouds_D5.2.2_-MODACloudMLQoSAbstractionsAndPredictionModelsSpecificationFinalVersion.pdf) ). Such extended PCMs also include
a user defined workload in order to assess both performance and cost of the modelled solution.

The tool is built on top of the Palladio Bench modelling environment but it differs significantly from
Palladio since it completes the modelling capabilities allowing more expressiveness in the definition of
the resource environment and workload specification. In particular, it maps the models onto different
instances of PCMs in order to perform all the analyses supported by the Palladio Bench tool for a daily
horizon. Moreover, it allows users to choose among different performance analysis engines, namely
LINE, LQNS or the Palladio built-in Simulation engine.
Users can specify the models defining the Cloud application using an intuitive graphical interface: [Creator 4Clouds](https://forge.modelio.org/projects/creator-4clouds/wiki).

Information about the performance of the considered Cloud resources are kept in a SQL database to
decouple its evolution from the one of the tool itself. The tool can be used either to evaluate the cost of a
fully described solution (application and Cloud configuration) according to the cost model defined in SPACE4Cloud seminal [paper](http://dl.acm.org/citation.cfm?doid=2462326.2462333) or to find a suitable (even multi-Cloud) configuration that minimises the application running cost while meeting QoS requirements.

A short tutorial on SPACE4Cloud is can be found [[here|SPACE4Cloud-short-tutorial]].

Below a high level presentation video of the tool: 

[![IMAGE ALT TEXT](http://img.youtube.com/vi/azhB8Oa0tDk/0.jpg)](http://www.youtube.com/watch?v=azhB8Oa0tDk "SPACE 4Clouds Exploitation video")!

and a webinar on the joint use of Creator 4Clouds and SPACE4Clouds:

[![IMAGE ALT TEXT](http://img.youtube.com/vi/uscYV2xtP1k/0.jpg)](http://www.youtube.com/watch?v=uscYV2xtP1k "Webinar: Model driven design of multi cloud applications with a priori QoS guarantees")!
