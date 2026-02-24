. What is the difference between getElementById, getElementsByClassName, and querySelector / querySelectorAll?

getElementById: শুধুমাত্র একটি নির্দিষ্ট ID ধরে element সিলেক্ট করে। এটি অনেক দ্রুত কাজ করে।

getElementsByClassName: একটি নির্দিষ্ট ক্লাসের সব এলিমেন্টকে একটি 'HTMLCollection' (অ্যারের মতো) হিসেবে রিটার্ন করে।

querySelector: CSS সিলেক্টর (যেমন: .class, #id, tag) ব্যবহার করে প্রথম যে এলিমেন্টটি মিলবে সেটি সিলেক্ট করে।

querySelectorAll: সব ম্যাচিং এলিমেন্টকে একটি 'NodeList' হিসেবে রিটার্ন করে।

How do you create and insert a new element into the DOM?
প্রথমে document.createElement('tagName') ব্যবহার করে এলিমেন্টটি তৈরি করতে হয়।

তারপর innerText বা innerHTML দিয়ে তার ভেতরে লেখা বা কন্টেন্ট সেট করা যায়।

সবশেষে appendChild() বা prepend() ব্যবহার করে সেটিকে DOM-এর কোনো একটি প্যারেন্ট এলিমেন্টের ভেতরে ঢুকিয়ে দিতে হয়।

What is Event Bubbling? And how does it work?
Event Bubbling হলো এমন একটি প্রক্রিয়া যেখানে কোনো এলিমেন্টে ইভেন্ট (যেমন: ক্লিক) হলে, সেই ইভেন্টটি তার প্যারেন্ট এলিমেন্টের দিকে উপরের দিকে উঠতে থাকে।

এটি প্রথমে টার্গেট এলিমেন্টে কাজ করে, তারপর তার প্যারেন্ট, তারপর তার গ্র্যান্ড-প্যারেন্ট—এভাবে পুরো document লেভেল পর্যন্ত পৌঁছায়।

What is Event Delegation in JavaScript? Why is it useful?

প্রতিটি চাইল্ড এলিমেন্টে আলাদা আলাদা ইভেন্ট লিসেনার না দিয়ে, তাদের কমন প্যারেন্ট এলিমেন্টে একটি লিসেনার দেওয়াকে Event Delegation বলে।

সুবিধা: এটি মেমোরি বাঁচায় এবং পরে ডাইনামিকভাবে কোনো নতুন এলিমেন্ট (যেমন: আমাদের নতুন জব কার্ড) অ্যাড করা হলে সেটির জন্য আলাদা করে কোড লিখতে হয় না, অটোমেটিক কাজ করে।

What is the difference between preventDefault() and stopPropagation() methods?
preventDefault(): ব্রাউজারের ডিফল্ট কাজ (যেমন: লিংকে ক্লিক করলে পেজ রিলোড হওয়া বা ফর্ম সাবমিট হওয়া) বন্ধ করে দেয়।

stopPropagation(): ইভেন্টটিকে উপরের দিকে বা প্যারেন্ট এলিমেন্টে যেতে বাধা দেয় (অর্থাৎ বাবলিং বন্ধ করে)।