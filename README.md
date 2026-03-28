
Conversation with Gemini
You said
MAKE A LOAN APPLICATION PAGE

Gemini said
Loan Application Form
This template is designed to be professional, clear, and legally structured. It can be adapted for personal, business, or community organization use.

1. Applicant Information
Full legal details of the person or entity requesting the loan.

Full Name / Organization Name: ____________________________________

Father’s/Husband’s Name (if individual): ___________________________

Date of Birth / Date of Incorporation: _______________________________

Permanent Address: ________________________________________________

Village/City: _________________ P.O.: _________________

District: ____________________ PIN: _________________

Phone Number: ____________________ Email: _____________________

Identity Proof (Aadhaar/PAN/Voter ID No.): __________________________

2. Loan Details
The specifics of the financial request.

Loan Amount Requested (in figures): ₹______________________________

Loan Amount (in words): ___________________________________________

Purpose of Loan:
[ ] Business Expansion  [ ] Personal/Medical  [ ] Agriculture  [ ] Community Project

Requested Repayment Period (Months/Years): ________________________

3. Repayment & Security
How and when the money will be returned.

Proposed Monthly Installment (EMI): ₹______________________________

Collateral/Security Offered (if any): ________________________________

Guarantor Name (if applicable): ____________________________________

Guarantor Contact: __________________________________________

4. Declaration
I hereby declare that the information provided above is true and correct to the best of my knowledge. I understand that any false statement may lead to the rejection of this application or legal action. I agree to abide by the terms and conditions set forth by the lender.

Applicant Signature: ____________________  Date: //2025

5. For Office Use Only
Application ID: ____________________

Status: [ ] Approved  [ ] Pending  [ ] Rejected

Approved Amount: ₹_________________ Interest Rate: ________%

Authorized Signatory: ____________________

Would you like me to translate this application into Assamese or generate a formal Loan Agreement document based on these details?

You said
MAKE A LOAN APPLICATION WEBSITE PAGE

Gemini said
For a professional and functional Loan Application Page, the design should focus on clarity, trust, and ease of use. Below is a modern, responsive web layout using HTML and Tailwind CSS (for styling).

You can copy this code into a single .html file and open it in any browser.

HTML
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Loan Application Form</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        body { background-color: #f3f4f6; font-family: 'Inter', sans-serif; }
    </style>
</head>
<body class="p-4 md:p-8">

    <div class="max-w-4xl mx-auto bg-white shadow-lg rounded-lg overflow-hidden">
        <div class="bg-blue-700 p-6 text-white text-center">
            <h1 class="text-2xl font-bold uppercase tracking-wide">Loan Application Portal</h1>
            <p class="text-blue-100 mt-2">Fast, secure, and transparent processing.</p>
        </div>

        <form action="#" method="POST" class="p-8 space-y-8">
            
            <div>
                <h2 class="text-lg font-semibold text-gray-800 border-b-2 border-blue-100 pb-2 mb-4">1. Personal Information</h2>
                <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
                    <div>
                        <label class="block text-sm font-medium text-gray-700">Full Name</label>
                        <input type="text" placeholder="John Doe" class="mt-1 block w-full border border-gray-300 rounded-md p-2 shadow-sm focus:ring-blue-500 focus:border-blue-500">
                    </div>
                    <div>
                        <label class="block text-sm font-medium text-gray-700">Father's / Guardian's Name</label>
                        <input type="text" placeholder="Legal Name" class="mt-1 block w-full border border-gray-300 rounded-md p-2 shadow-sm focus:ring-blue-500 focus:border-blue-500">
                    </div>
                    <div>
                        <label class="block text-sm font-medium text-gray-700">Email Address</label>
                        <input type="email" placeholder="example@mail.com" class="mt-1 block w-full border border-gray-300 rounded-md p-2 shadow-sm">
                    </div>
                    <div>
                        <label class="block text-sm font-medium text-gray-700">Mobile Number</label>
                        <input type="tel" placeholder="+91 00000-00000" class="mt-1 block w-full border border-gray-300 rounded-md p-2 shadow-sm">
                    </div>
                </div>
            </div>

            <div>
                <h2 class="text-lg font-semibold text-gray-800 border-b-2 border-blue-100 pb-2 mb-4">2. Loan Specifications</h2>
                <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
                    <div>
                        <label class="block text-sm font-medium text-gray-700">Loan Amount (₹)</label>
                        <input type="number" placeholder="50,000" class="mt-1 block w-full border border-gray-300 rounded-md p-2 shadow-sm">
                    </div>
                    <div>
                        <label class="block text-sm font-medium text-gray-700">Loan Purpose</label>
                        <select class="mt-1 block w-full border border-gray-300 rounded-md p-2 shadow-sm">
                            <option>Business Expansion</option>
                            <option>Education</option>
                            <option>Personal / Medical</option>
                            <option>Community Welfare</option>
                        </select>
                    </div>
                    <div>
                        <label class="block text-sm font-medium text-gray-700">Repayment Period (Months)</label>
                        <input type="number" placeholder="12" class="mt-1 block w-full border border-gray-300 rounded-md p-2 shadow-sm">
                    </div>
                </div>
            </div>

            <div>
                <h2 class="text-lg font-semibold text-gray-800 border-b-2 border-blue-100 pb-2 mb-4">3. KYC Documents</h2>
                <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
                    <div class="border-2 border-dashed border-gray-200 rounded-lg p-4 text-center">
                        <label class="block text-sm font-medium text-gray-600 mb-2">Upload ID Proof (Aadhaar/PAN)</label>
                        <input type="file" class="text-xs text-gray-500">
                    </div>
                    <div class="border-2 border-dashed border-gray-200 rounded-lg p-4 text-center">
                        <label class="block text-sm font-medium text-gray-600 mb-2">Income Proof / Bank Statement</label>
                        <input type="file" class="text-xs text-gray-500">
                    </div>
                </div>
            </div>

            <div class="bg-gray-50 p-4 rounded-md border border-gray-200">
                <div class="flex items-start">
                    <div class="flex items-center h-5">
                        <input id="terms" type="checkbox" class="focus:ring-blue-500 h-4 w-4 text-blue-600 border-gray-300 rounded">
                    </div>
                    <div class="ml-3 text-sm">
                        <label for="terms" class="font-medium text-gray-700">Declaration</label>
                        <p class="text-gray-500 italic text-xs">I hereby certify that the information above is true and I authorize the lender to verify my credit history. I agree to the 2025-26 lending terms.</p>
                    </div>
                </div>
            </div>

            <div class="text-center pb-4">
                <button type="submit" class="w-full md:w-1/2 bg-blue-600 hover:bg-blue-800 text-white font-bold py-3 px-6 rounded-lg transition duration-200 shadow-lg">
                    SUBMIT APPLICATION
                </button>
            </div>
        </form>
    </div>

</body>
</html>
