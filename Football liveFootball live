name: global_football_hub
description: Copyright-safe football live score and stats app.
publish_to: "none"
version: 1.0.0+1

environment:
  sdk: ">=3.3.0 <4.0.0"

dependencies:
  flutter:
    sdk: flutter
  http: ^1.2.2
  import 'dart:async';
import 'dart:convert';
import 'package:flutter/material.dart';
import 'package:http/http.dart' as http;

void main() => runApp(const GlobalFootballHubApp());

class GlobalFootballHubApp extends StatelessWidget {
  const GlobalFootballHubApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'Global Football Hub',
      debugShowCheckedModeBanner: false,
      theme: ThemeData.dark(useMaterial3: true).copyWith(
        colorScheme: ColorScheme.fromSeed(
          seedColor: const Color(0xFF16A34A),
          brightness: Brightness.dark,
        ),
      ),
      home: const HomeScreen(),
    );
  }
}

class MatchModel {
  final String id, league, country, homeTeam, awayTeam, status;
  final int homeGoals, awayGoals;
  final int? elapsed;
  final String? venue;

  MatchModel({
    required this.id,
    required this.league,
    required this.country,
    required this.homeTeam,
    required this.awayTeam,
    required this.homeGoals,
    required this.awayGoals,
    required this.status,
    this.elapsed,
    this.venue,
  });

  factory MatchModel.fromJson(Map<String, dynamic> json) => MatchModel(
        id: '${json['fixture']?['id'] ?? ''}',
        league: json['league']?['name'] ?? 'League',
        country: json['league']?['country'] ?? 'International',
        homeTeam: json['teams']?['home']?['name'] ?? 'Home',
        awayTeam: json['teams']?['away']?['name'] ?? 'Away',
        homeGoals: (json['goals']?['home'] as num?)?.toInt() ?? 0,
        awayGoals: (json['goals']?['away'] as num?)?.toInt() ?? 0,
        status: json['fixture']?['status']?['short'] ?? 'NS',
        elapsed: (json['fixture']?['status']?['elapsed'] as num?)?.toInt(),
        venue: json['fixture']?['venue']?['name'],
      );
}

class FootballApiService {
  static const String proxyBaseUrl = 'https://YOUR_BACKEND_DOMAIN';

  Future<List<MatchModel>> getMatches({String filter = 'live'}) async {
    final res = await http
        .get(Uri.parse('$proxyBaseUrl/api/matches?filter=$filter'))
        .timeout(const Duration(seconds: 12));
    if (res.statusCode != 200) throw Exception('HTTP ${res.statusCode}');
    final decoded = jsonDecode(res.body) as Map<String, dynamic>;
    final list = (decoded['response'] as List<dynamic>? ?? []);
    return list.map((e) => MatchModel.fromJson(e as Map<String, dynamic>)).toList();
  }
}

class HomeScreen extends StatefulWidget {
  const HomeScreen({super.key});
  @override
  State<HomeScreen> createState() => _HomeScreenState();
}

class _HomeScreenState extends State<HomeScreen> {
  final _api = FootballApiService();
  String _filter = 'live', _search = '';
  final Set<String> _favorites = {};
  late Future<List<MatchModel>> _future;
  Timer? _timer;

  @override
  void initState() {
    super.initState();
    _future = _api.getMatches(filter: _filter);
    _timer = Timer.periodic(const Duration(seconds: 60), (_) {
      if (_filter == 'live' && mounted) _reload();
    });
  }

  @override
  void dispose() {
    _timer?.cancel();
    super.dispose();
  }

  void _reload() => setState(() => _future = _api.getMatches(filter: _filter));

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text('Global Football Hub'),
        actions: [
          IconButton(
            icon: const Icon(Icons.star),
            onPressed: () => showModalBottomSheet(
              context: context,
              builder: (_) => Padding(
                padding: const EdgeInsets.all(16),
                child: Column(
                  mainAxisSize: MainAxisSize.min,
                  crossAxisAlignment: CrossAxisAlignment.start,
                  children: [
                    const Text('প্রিয় ক্লাব / দেশ', style: TextStyle(fontSize: 18, fontWeight: FontWeight.bold)),
                    const SizedBox(height: 10),
                    _favorites.isEmpty
                        ? const Text('এখনো কোনো দল সেভ করা হয়নি।')
                        : Wrap(spacing: 8, children: _favorites.map((t) => Chip(label: Text(t))).toList()),
                  ],
                ),
              ),
            ),
          ),
        ],
        bottom: PreferredSize(
          preferredSize: const Size.fromHeight(58),
          child: Padding(
            padding: const EdgeInsets.fromLTRB(12, 0, 12, 10),
            child: TextField(
              decoration: InputDecoration(
                hintText: 'দেশ, লিগ বা ক্লাব খুঁজুন...',
                prefixIcon: const Icon(Icons.search),
                filled: true,
                border: OutlineInputBorder(borderRadius: BorderRadius.circular(12), borderSide: BorderSide.none),
              ),
              onChanged: (v) => setState(() => _search = v.trim().toLowerCase()),
            ),
          ),
        ),
      ),
      body: Column(
        children: [
          const SizedBox(height: 8),
          SegmentedButton<String>(
            segments: const [
              ButtonSegment(value: 'live', label: Text('LIVE')),
              ButtonSegment(value: 'upcoming', label: Text('Upcoming')),
              ButtonSegment(value: 'finished', label: Text('Finished')),
            ],
            selected: {_filter},
            onSelectionChanged: (s) {
              _filter = s.first;
              _reload();
            },
          ),
          Expanded(
            child: RefreshIndicator(
              onRefresh: () async => _reload(),
              child: FutureBuilder<List<MatchModel>>(
                future: _future,
                builder: (context, snap) {
                  if (snap.connectionState == ConnectionState.waiting) {
                    return const Center(child: CircularProgressIndicator());
                  }
                  if (snap.hasError) {
                    return Center(child: Text('ডেটা লোড হয়নি: ${snap.error}'));
                  }
                  final list = (snap.data ?? []).where((m) {
                    if (_search.isEmpty) return true;
                    return [m.homeTeam, m.awayTeam, m.league, m.country]
                        .any((x) => x.toLowerCase().contains(_search));
                  }).toList();
                  if (list.isEmpty) return const Center(child: Text('কোনো ম্যাচ পাওয়া যায়নি'));
                  return ListView.builder(
                    itemCount: list.length,
                    itemBuilder: (_, i) {
                      final m = list[i];
                      final isFav = _favorites.contains(m.homeTeam) || _favorites.contains(m.awayTeam);
                      return Card(
                        margin: const EdgeInsets.symmetric(horizontal: 12, vertical: 6),
                        child: ListTile(
                          onTap: () => Navigator.push(context, MaterialPageRoute(builder: (_) => MatchDetailScreen(match: m))),
                          title: Text('${m.homeTeam}  ${m.homeGoals} - ${m.awayGoals}  ${m.awayTeam}', style: const TextStyle(fontWeight: FontWeight.bold)),
                          subtitle: Text('${m.country} • ${m.league}'),
                          trailing: Row(
                            mainAxisSize: MainAxisSize.min,
                            children: [
                              Text(m.elapsed != null ? "${m.elapsed}'" : m.status),
                              IconButton(
                                icon: Icon(isFav ? Icons.star : Icons.star_border, color: isFav ? Colors.amber : null),
                                onPressed: () => setState(() => _favorites.contains(m.homeTeam) ? _favorites.remove(m.homeTeam) : _favorites.add(m.homeTeam)),
                              ),
                            ],
                          ),
                        ),
                      );
                    },
                  );
                },
              ),
            ),
          ),
        ],
      ),
    );
  }
}

class MatchDetailScreen extends StatelessWidget {
  final MatchModel match;
  const MatchDetailScreen({super.key, required this.match});
  @override
  Widget build(BuildContext context) => Scaffold(
        appBar: AppBar(title: Text(match.league)),
        body: Padding(
          padding: const EdgeInsets.all(20),
          child: Column(
            children: [
              Text(match.country),
              const SizedBox(height: 24),
              Row(
                mainAxisAlignment: MainAxisAlignment.spaceAround,
                children: [
                  Expanded(child: Text(match.homeTeam, textAlign: TextAlign.center, style: const TextStyle(fontSize: 20, fontWeight: FontWeight.bold))),
                  Text('${match.homeGoals} - ${match.awayGoals}', style: const TextStyle(fontSize: 32, fontWeight: FontWeight.w900)),
                  Expanded(child: Text(match.awayTeam, textAlign: TextAlign.center, style: const TextStyle(fontSize: 20, fontWeight: FontWeight.bold))),
                ],
              ),
              const SizedBox(height: 12),
              Text(match.elapsed != null ? "চলমান: ${match.elapsed}'" : 'স্ট্যাটাস: ${match.status}'),
              if (match.venue != null) Text('\nভেন্যু: ${match.venue}'),
              const Spacer(),
              const Text('কপিরাইট-সেফ লাইভ স্কোর ও স্ট্যাটস অ্যাপ (ভিডিও স্ট্রিমিং নেই)।', style: TextStyle(fontSize: 12, color: Colors.grey)),
            ],
          ),
        ),
      );
}import express from "express";
const app = express();
const PORT = process.env.PORT || 3000;
const API_KEY = process.env.FOOTBALL_API_KEY;
const cache = new Map();

app.get("/api/matches", async (req, res) => {
  try {
    const filter = req.query.filter || "live";
    const now = Date.now();
    const hit = cache.get(filter);
    if (hit && hit.expires > now) return res.json(hit.data);

    const date = new Date().toISOString().slice(0, 10);
    const url =
      filter === "upcoming"
        ? `https://v3.football.api-sports.io/fixtures?date=${date}&status=NS`
        : filter === "finished"
        ? `https://v3.football.api-sports.io/fixtures?date=${date}&status=FT`
        : "https://v3.football.api-sports.io/fixtures?live=all";

    const r = await fetch(url, { headers: { "x-apisports-key": API_KEY } });
    const data = await r.json();
    cache.set(filter, { expires: now + 30_000, data });
    res.json(data);
  } catch {
    res.status(500).json({ error: "Failed to fetch matches" });
  }
});

app.listen(PORT, () => console.log(`Proxy running on ${PORT}`));


