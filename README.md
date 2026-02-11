# Class-3-Flutter-Layout-Widgets

<pre>
  class BasicWidgets extends StatelessWidget {
  const BasicWidgets({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Basic Widgets')),
      body: Center(
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: [
            const Text(
              'Hello Flutter!',
              style: TextStyle(fontSize: 32, fontWeight: FontWeight.bold),
            ),
            const SizedBox(height: 30),

            Image.asset('assets/flutter_logo.png', width: 150),  // Image

            const SizedBox(height: 30),

            const Icon(Icons.favorite, size: 80, color: Colors.red),  // Icon

            const SizedBox(height: 30),

            ElevatedButton(
              onPressed: () {},
              child: const Text('Click Me'),
            ),
          ],
        ),
      ),
    );
  }
}
</pre>
