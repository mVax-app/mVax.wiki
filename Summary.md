## Developers
* Alison Huang
* Matt Tribby
* Rob Steilberg
* Steven Yang

## Client
* Lavanya Vasudevan
* Dennis Clements

## Overview
Despite a national routine immunization program in Honduras, children in resource-limited settings, such as on Roatan, remain susceptible to preventable infections due to delays in, refusal to accept, or lack of access to vaccinations. In Honduras specifically, the current vaccination record system is all paper, a problem that our project will address. Their national routine immunization program needs strategies to rapidly identify and reach under-immunized or unimmunized children. This includes development of robust data systems that collect and manage vaccination data for tracking, record-keeping, and resource-allocation. Furthermore, there is a component to vaccinations that is contingent on proper timing. A large problem for local physicians in the target region is managing the disparate vaccination schedules of all of their child patients.

## Target Users
This project aims to serve Clinica Esperanza, a low-cost provider of medical services in Roatan, Honduras, that is primarily funded via donations. Patients can receive services from the walk-in medical clinic, women’s health center, pediatrics inpatient hospital, adult and pediatrics dental clinics with support from a laboratory and pharmacy. The clinic also provides outreach clinics and community health education programs. Ideally, clinicians who work with Clinica Esperanza will be able to use the product to record immunization info for patients of the clinic. The project will also benefit the Offices of the Secretariat of Health in Roatan.

## Value
This application will streamline the process of recording immunization data, allowing clinicians and health professionals to be able to access and update records in an unified location. It will also eliminate the need for paper records, improving the reliability of the data. This reduces the time spent on administrative tasks for clinics and enables practitioners to focus more on delivering health services.

Ideally, we will streamline the process of vaccinating children so that we clinicians will be able to see more patients per day instead of spending time on filling out forms. Currently, Clinica Esperanza vaccinates about 10-50 children per day, and we would like to be able to increase this number through the use of our application.

## Functionality
At its core, the final product will efficiently record immunization info for patients of Clinica Esperanza regardless of internet availability, vastly reducing the need for complicated and outdated immunization forms. The product will be user-friendly so that any clinician can easily learn how to use the application. Importantly, the app will be language-configurable--since primary users will be Spanish-speaking clinicians in Honduras, we will include internationalization support with an emphasis on the Spanish language.

We envision that clinicians will be able to input pertinent information about the vaccine given. This information will then be stored in an online database. Importantly, clinicians will be able to query vaccine information for particular patients from the database and have the necessary information according to the Honduran vaccine forms presented to them.

Another potential feature would be the ability to generate a PDF of the Honduran vaccine forms based off of an entry for a patient in the database.

## Technical Recommendation
The client and team have agreed to implement the product as an Android application since Android-based smartphones are widely available throughout Honduras compared to the iOS and iPhone platforms. Furthermore, a mobile application will ensure that clinicians can continue to use the product even during periods of power loss. Android natively supports internationalization of strings; this is how we plan to implement internationalization. We currently anticipate the need for a hosted database, which will incur expenses that may ultimately need to be paid by Clinica Esperanza after the semester or year. We will be providing the physical hardware through Duke, so the hardware costs will be small or nonexistent for Clinica Esperanza, though future hardware replacement may incur a cost.