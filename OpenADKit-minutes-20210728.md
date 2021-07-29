# Agenda

- Nomination of co-chair
- Update on progress towards 0.5 release (5 minutes, Tier4)
- Agree deliverables for 0.6 release (10 minutes, Matt)
- Agree scope of Open AD Kit (30 minutes, Matt)
- Open AD Kit Specifications/Documentation template (10 minutes, CJ/Matt)
- AOB (5 minutes)

# Backlog

- enabling Safety Certified Solutions based on Open AD Kit
- Open AD Kit reference Hardware Specification

---

[Slides for meeting](uploads/7cdc73b1aa69320a3da9f0d7a4b51ac9/OpenADKit_wk30.pdf)

# Minutes

## Nomination of co-chair

David Walmroth has put his name forward for co-chair.  We are checking to see if this needs to be ratified by the TSC.

## Update on progress towards 0.5 release (5 minutes, Tier4)

Tanzawa-san confirms that the image of Autoware.auto works with N1SDP.  The image has been shared with AWS and Arm.

I believe this meets the requirements for the 0.5 release.

## Agree deliverables for 0.6 release (10 minutes, Matt)

AWF to setup a meeting to talk about setting up the storefront.  CJ to cover from the AWF side.  CJ will cover the branding aspects with Larry.

Tanzawa - has questions on the process of uploading.  Wants to check if APM is required for upload.  Need technical details on how to package for marketplace.  But there are strict requirements for security to ensure that containers are safe.  Stefano will check with their marketplace specialists.

Andreas wants to know about the delivery of the base platform and the base containers.  Also a question about what the base of the container image is - what the FROM of the Dockerfile is.  Does it need to be the same as the host OS from a support perspective?

Are we mandating that all deliverables to the storefront use the same FROM line?

Kraken platform in currently in limited manufacturing.  The DevKit platform is currently running Ubuntu 20.04, yocto recipes in progress.

Kraken is a SystemReady SR compliant so it will be EDK2 and ACPI compilant.  ADLink will be taking it through a SR validation process.

0.6 will be targeting N1SDP and Kraken.

SUSE update on 15.3 release of OpenSUSE for N1SDP for this platform.

## Agree scope of Open AD Kit (30 minutes, Matt)

Overview of the Vision and Mission statements.

Joe - we are trying to lower the bar for getting a system up and running.  It is more of an enablement platform to remove risk and complexity.

Stephen - Agree, the sentence is too long.  This is cloud native.  We are delivering components that can be combined in a final solution.  We may need security in the mission.

Andreas - is there a document that outlines the security?  You should look at PARSEC that covers the security angle.  Joes states that the security is derived from ROS2 security model which is documented in openRobotics.

Skipped the scope because of time - will discuss later

## Open AD Kit Specifications/Documentation template (10 minutes, CJ/Matt)

Takeuchi introduces Tier4's ideas on Documentation.  [Slides](uploads/d707d3fc98b16ec886e754fee95f1fd2/210729_referencedesign.pdf)
![image](uploads/0225d8b6d2d397dd7ab7120770a994fd/image.png)

We need to define requirements for module though API's to the Autoware platform.  They have an example of the Vehicle integration (link to confluence page).

Open question is should Open AD kit be specifying just the Autoware API, or do we need to be specifying anything blow this interface?

We need to understand the scope of what is needed to document Autoware as a complete solution and the subeset that is needed for Open AD Kit.







## AOB (5 minutes)

---

[OpenADKit_wk30.pdf](uploads/7cdc73b1aa69320a3da9f0d7a4b51ac9/OpenADKit_wk30.pdf)