The [getSiemensQC standalone application](https://github.com/EllenWasbo/getSiemensQC/wiki) is now included into the automation templates in ImageQC and other vendor type QC reports are included. Currently these are included:

* Siemens CT Constancy and Siemens PET Daily QC (copied code from getSiemensQC to automate this process further)
* Siemens PET Daily QC xml files from Siemens PET-MR (QC…xml)
* Philips MR ACR and PIQT (read transmit gain and central frequency)
* GE QAP (xray)

For reading the PDF files in the same format as copy this to clipboard the reading is performed via an Excel macro where Acrobat Reader open, Ctrl+A, Ctrl+C to get the content to clipboard. This process should be performed with hands off to avoid changing the focus and active window during the process. Test the process with the example PDF (find the 'Test' button in User settings - Automation templates - Common settings) and follow the instructions to troubleshoot if it doesn't work.

![image](https://user-images.githubusercontent.com/16964680/132756762-410bc07f-29d4-4f65-b97b-7def3ee2b777.png)
