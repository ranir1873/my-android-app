# my-android-app
My Android Application

name: Build NEXORA AI APK

on:
  workflow_dispatch:

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Setup Flutter
        uses: subosito/flutter-action@v2
        with:
          channel: stable

      - name: Create Flutter App
        run: |
          flutter create --org com.nexora.ai nexora_ai
          cd nexora_ai
          cat > lib/main.dart <<'EOF'
          import 'package:flutter/material.dart';

          void main() => runApp(const NexoraApp());

          class NexoraApp extends StatelessWidget {
            const NexoraApp({super.key});

            @override
            Widget build(BuildContext context) {
              return MaterialApp(
                debugShowCheckedModeBanner: false,
                theme: ThemeData.dark(),
                home: const HomePage(),
              );
            }
          }

          class HomePage extends StatelessWidget {
            const HomePage({super.key});

            @override
            Widget build(BuildContext context) {
              return Scaffold(
                backgroundColor: const Color(0xFF081426),
                appBar: AppBar(
                  backgroundColor: const Color(0xFF081426),
                  title: const Text('NEXORA AI'),
                  centerTitle: true,
                ),
                body: Padding(
                  padding: const EdgeInsets.all(20),
                  child: Column(
                    crossAxisAlignment: CrossAxisAlignment.start,
                    children: [
                      const Text(
                        'Your AI Universe',
                        style: TextStyle(
                          fontSize: 28,
                          fontWeight: FontWeight.bold,
                        ),
                      ),
                      const SizedBox(height: 10),
                      const Text('What would you like to create?'),
                      const SizedBox(height: 25),
                      Expanded(
                        child: GridView.count(
                          crossAxisCount: 2,
                          crossAxisSpacing: 14,
                          mainAxisSpacing: 14,
                          children: const [
                            FeatureCard('AI Chat', Icons.chat),
                            FeatureCard('AI Image', Icons.image),
                            FeatureCard('AI Voice', Icons.mic),
                            FeatureCard('AI Video', Icons.movie),
                            FeatureCard('AI Coding', Icons.code),
                            FeatureCard('AI Search', Icons.search),
                          ],
                        ),
                      ),
                    ],
                  ),
                ),
              );
            }
          }

          class FeatureCard extends StatelessWidget {
            final String title;
            final IconData icon;

            const FeatureCard(this.title, this.icon, {super.key});

            @override
            Widget build(BuildContext context) {
              return Card(
                color: const Color(0xFF142943),
                shape: RoundedRectangleBorder(
                  borderRadius: BorderRadius.circular(20),
                ),
                child: Center(
                  child: Column(
                    mainAxisSize: MainAxisSize.min,
                    children: [
                      Icon(icon, size: 38, color: Colors.tealAccent),
                      const SizedBox(height: 12),
                      Text(title),
                    ],
                  ),
                ),
              );
            }
          }
          EOF

      - name: Build APK
        run: |
          cd nexora_ai
          flutter build apk --release

      - name: Upload APK
        uses: actions/upload-artifact@v4
        with:
          name: NEXORA-AI-APK
          path: nexora_ai/build/app/outputs/flutter-apk/app-release.apk
