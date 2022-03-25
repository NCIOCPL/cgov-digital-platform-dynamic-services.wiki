When a request comes in for the path `/clinicaltrials/<trial_id>` it is handled by the clinical trials redirection module ([NCI.ClinicalTrials.NCTIDRedirectModule](https://github.com/NCIOCPL/cgov-digital-platform-dynamic-services/blob/develop/Modules/CTS/HttpModules/NCTIDRedirectModule.cs))

IFF the path is `/clinicaltrials/<trial_id>`

The decision tree for how to redirect is:

Look up `<trial_id>` (assumes `<trial_id>` is either an NCI ID or an NCT ID)

Was `<trial_id>` found?
    **Yes:** Redirect to the trial details page.
    **No:**  Continue

Does `<trial_id>` match the format NCT followed by 1-8 digits (`^NCT[0-9]{1,8}$`)?
    **Yes:** Redirect to clinicaltrials.gov
    **No:**  Continue

Did execution get this far?
    **Yes:** Return a 404 status.
